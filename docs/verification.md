# Verification

What was checked, how and when. The README states only what this page shows, or says "expected" and why.

| # | Check | How | Result |
|---|---|---|---|
| V1 | The step-1 schema is a valid JSON Schema (draft 2020-12) | `uvx check-jsonschema --check-metaschema kit/avm-discovery/schema/candidates.schema.json` (also in CI) | Passed, 2026-12-08 |
| V2 | The external links of the README and the docs resolve | `curl -sL -o /dev/null -w '%{http_code}'` on each link | Passed (all 200), 2026-12-08 |
| V8 | The README's product claims (Azure MCP Terraform and Policy tools, Terraform MCP private registry, `PolicyResources`, prompt-file `agent:` field) match official docs | Read each linked page | Passed, 2026-12-08 |
| V3 | Step 1 produces a schema-valid JSON file and a one-page summary on a real `azurerm` repository | Step 1 followed by a coding agent from its CLI (not from VS Code) on two public repositories (a 19-root azd project, then a 1-root project with 7 local modules), read from their local clones; then `uvx check-jsonschema --schemafile avm-discovery/schema/candidates.schema.json avm-discovery/out/*.candidates.json`, and a script that checks every `file:line` reference against the clone | Passed, 2026-12-08: 11 + 11 candidates, schema valid, 163 + 99 references all resolve, the clones unchanged. The run added two rules to step 1 (instances per block, module provider ranges) |
| V4 | The `tools:` lists of the prompts match the tool names VS Code shows | Open each prompt in VS Code and compare with *Configure Tools* | Pending |
| V5 | Step 2 produces a catalogue and module skeletons that pass `terraform validate` | Step 2 followed by a coding agent from its CLI on the step-1 files of two public repositories (19 roots with azurerm 5.x; 1 root with 7 local modules and azurerm 4.x); `terraform fmt`, `init -backend=false` and `validate` on each example (Terraform 1.15.8) | Passed, 2026-12-08: catalogue of 6 modules, 3 skeletons valid against the real AVM modules. Led to D9 and D10 |
| V6 | The Resource Graph query returns non-compliant resources with their policy context | `az graph query` as in the README, on one test subscription | Passed, 2026-12-08: 189 non-compliant states, each with its assignment, definition and effect |
| V7 | Step 3 classifies the findings and validates changed modules with `policy-library-avm` | Step 3 followed by a coding agent from its CLI on the outputs of V5 and V6; the changed module's example planned with `terraform plan -refresh=false` and checked with conftest 0.71.1 | Passed, 2026-12-08: 10 top findings classified (A–G), 2 exemptions proposed, one modify-policy drift risk found; the storage wrapper 0.2.0 passes avmsec 50/51 (the customer-managed-key rule is out of its scope) and APRL 79/79. Led to D11 |
