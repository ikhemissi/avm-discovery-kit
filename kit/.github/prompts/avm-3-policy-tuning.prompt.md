---
description: "Step 3 — Use Azure Policy compliance and assignments to fine-tune the module catalogue"
agent: agent
tools: ['search', 'read', 'edit', 'execute', 'azure-mcp/*', 'terraform/*']
argument-hint: "scope=<management group or subscription id>"
---
# Role
You are the governance engineer. Reconcile the module catalogue with what Azure Policy actually observes and enforces on scope ${input:scope}. Follow `.github/instructions/avm-discovery.instructions.md`.

# Inputs
- `avm-discovery/out/catalogue.md` and `avm-discovery/out/modules/**`
- Policy assignments: use the Azure MCP policy tool to list assignments (definitions, effects, parameters, enforcement mode) for ${input:scope}. Save as `avm-discovery/out/policy-assignments.json`.
- Non-compliance: `avm-discovery/out/policy-noncompliance.json`, exported with `avm-discovery/queries/policy-noncompliance.kql` (Azure Resource Graph). If missing, stop and ask for it.
- Optional: plan JSON of a module example for plan-level validation.

# Steps
1. **Map findings to modules.** Join non-compliant resources → resource type → catalogue module → the attribute(s) referenced by the policy rule (`field` aliases). Aggregate by policy definition: count, repos/subscriptions, effect.
2. **Classify each finding:**
   | Class | Action on the module |
   |---|---|
   | A. Fixable by an attribute the module sets | Change enforced/default value |
   | B. Should be blocked before deploy | Add `validation`/`precondition` mirroring the rule |
   | C. Module input allows a non-compliant value | Restrict or remove the input |
   | D. Requires a satellite (diag, PE, lock, CMK) | Make the AVM interface mandatory or default-on |
   | E. Handled by platform DINE/Modify policy | Do **not** duplicate in module; avoid drift with `ignore_changes` only if justified |
   | F. Legitimate exception | Propose a scoped exemption, not a module change |
   | G. Not IaC-addressable / false positive | Document |
3. **Detect conflicts.** Settings the modules deploy that an active `deny` policy would reject, and Modify/DINE policies that will cause perpetual Terraform drift.
4. **Validate.** For each changed module, run the Azure MCP Terraform "validate plan/workspace against policies" tool (policy-library-avm via conftest) on the example. Report pass/fail per rule; do not claim compliance with the customer's own policies from this check alone.
5. **Prioritise** changes by (non-compliant resources fixed × severity) / effort.

# Output
- `avm-discovery/out/policy-tuning.md`:
  1. Summary: top 10 policy findings and the module change that addresses each
  2. Per-module change list (diff-style: before → after, with policy definition id as evidence)
  3. Conflicts and drift risks
  4. Exemptions proposed (scope, justification, expiry)
  5. Residual findings not addressed by IaC
- Apply class A–D changes to `avm-discovery/out/modules/**` on a branch and bump each module's version in its README changelog (semver: new validation = minor, removed input = major).
