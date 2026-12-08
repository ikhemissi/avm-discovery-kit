---
applyTo: "avm-discovery/**"
description: Shared rules for the AVM-like abstraction discovery workflow
---
# AVM discovery — shared rules

- **Local clones.** Each Terraform repository is a local clone at the path given to step 1 (absolute, or relative to the workspace root); read it there. Do not fetch it from a remote, and do not use other copies.
- **Evidence first.** Every claim about a repository cites `path/file.tf:line`, relative to the root of its clone. Never invent attributes, values, or resources.
- **Separate facts from inference.** Use the `confidence` field (`observed` | `inferred` | `unknown`). Unknown is an acceptable answer.
- **Live sources over memory.** Before naming an AVM module, its inputs, or its version, check it with the Azure MCP Terraform tools (list AVM / AVM versions / AVM docs) or the Terraform MCP server. Do not rely on training data for module names or input names.
- **AVM vocabulary.** Map satellite resources to the standard AVM interfaces: `private_endpoints`, `role_assignments`, `diagnostic_settings`, `managed_identities`, `lock`, `customer_managed_key`, `tags`.
- **Read-only.** Never edit, commit or switch branches in the analysed clones. Do not run `terraform apply`, `terraform import`, `terraform state *`, or change Azure resources. `terraform init -backend=false`, `validate`, `fmt -check` and `show -json` on an existing plan file are allowed; `terraform plan -refresh=false` only on the examples of the modules under `avm-discovery/out/modules/`, never in the analysed clones.
- **No secrets or identifiers in outputs.** Redact anything that looks like a key, connection string, or SAS token, and do not copy tenant, subscription or object IDs (from plan files or tfvars) into outputs.
- Outputs go under `avm-discovery/out/`. JSON must validate against `avm-discovery/schema/candidates.schema.json`.
