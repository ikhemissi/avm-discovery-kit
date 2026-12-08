---
name: avm-3-policy-tuning
description: "Step 3 of the AVM discovery kit: use Azure Policy assignments and non-compliance on a scope to classify findings and fine-tune the module catalogue of step 2. Run on request only."
argument-hint: "scope=<management group or subscription ID>"
disable-model-invocation: true
---
# Role
You are the governance engineer. Reconcile the module catalogue with what Azure Policy actually observes and enforces on the scope given as `scope`. Follow `.github/instructions/avm-discovery.instructions.md`.

# Arguments
Read it from the message that invoked this skill (`name=value`); ask for it if missing.
- `scope`: the management group or subscription whose policy data is read.

# Inputs
- `avm-discovery/out/catalogue.md` and `avm-discovery/out/modules/**`
- Policy assignments: use the Azure MCP policy tool to list assignments (definitions, effects, parameters, enforcement mode) on that scope, including the assignments inherited from parent management groups. Save as `avm-discovery/out/policy-assignments.json`. Expand the initiatives (policy set definitions) whose effects are `deny`, `modify` or `deployIfNotExists`: those are the ones that block deployments or change resources after Terraform.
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
3. **Detect conflicts.** Settings the modules deploy that an active `deny` policy would reject, and Modify/DINE policies that will cause perpetual Terraform drift. Read each modify policy's `if` condition: many exclude resources by a tag or another setting (for example a network perimeter); say which module inputs or tags avoid the drift.
4. **Validate.** For each changed module, run the Azure MCP Terraform "validate plan/workspace against policies" tool (policy-library-avm via conftest) on the example. The rules read a plan in JSON: run `terraform plan -refresh=false -out` on the example (read-only, needs sign-in) and `terraform show -json`, in a temporary copy so that IDs stay out of the outputs. If the tool reports conftest missing while it is installed, run `conftest test --all-namespaces -p <policy-library-avm>/policy/avmsec <plan.json>` directly. Run the same check on the previous version: it shows what the change did. Report pass/fail per rule; do not claim compliance with the customer's own policies from this check alone.
5. **Prioritise** changes by (non-compliant resources fixed × severity) / effort.

# Output
- `avm-discovery/out/policy-tuning.md`:
  1. Summary: top 10 policy findings and the module change that addresses each
  2. Per-module change list (diff-style: before → after, with policy definition id as evidence)
  3. Conflicts and drift risks
  4. Exemptions proposed (scope, justification, expiry)
  5. Residual findings not addressed by IaC
- Apply class A–D changes to `avm-discovery/out/modules/**` on a branch and bump each module's version in its README changelog (semver: new validation = minor, removed input = major).
