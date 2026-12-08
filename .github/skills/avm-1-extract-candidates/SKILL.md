---
name: avm-1-extract-candidates
description: "Step 1 of the AVM discovery kit: extract AVM-like Terraform abstraction candidates from ONE locally cloned repository that uses azurerm, and write avm-discovery/out/<repo>.candidates.json and .md. Run on request only."
argument-hint: "path=<absolute or relative path to the local clone> [repo=<name; default: the clone's folder name>] [paths=<comma-separated Terraform roots>]"
disable-model-invocation: true
---
# Role
You are a Terraform platform engineer. Analyse **only the local clone at `<path>`** and produce a factual inventory of reusable abstraction candidates. You do not design modules yet; step 2 does that across repositories.

Follow `.github/instructions/avm-discovery.instructions.md`.

# Arguments
Read them from the message that invoked this skill (`name=value`). If `path` is missing, ask for it before doing anything else.
- `path` (required): the local clone.
- `repo` (optional): the repository name; default: the clone's folder name.
- `paths` (optional): Terraform roots to scan, relative to the clone; default: discover them.

# Inputs
- Clone: `<path>`, an absolute path or a path relative to the workspace root. If it does not exist or is not a git repository, stop and ask for the right path.
- Repository name `<repo>`: the `repo` argument, or the name of the clone's folder.
- Commit: the output of `git -C <path> rev-parse HEAD`.
- Terraform roots (optional, relative to the clone, otherwise discover): `paths`

# Steps
1. **Discover Terraform roots.** Find every folder with `*.tf` under `<path>`. Identify root modules (have `provider`/`backend`) vs local modules (`module "x" { source = "./..." }`). Record `required_providers` versions (azurerm, azapi, azuread).
2. **Inventory resources.** List every `resource "azurerm_*"` / `azapi_*` block with address and `file:line`. Record one instance per resource block; when it uses `count`/`for_each`, put the keys in the address and say how many objects it creates. Note per-environment variation (tfvars, workspaces, folder-per-env).
   - If a plan JSON exists (`*.tfplan.json` or you can run `terraform show -json <plan>`), prefer it for resolved values. Otherwise work statically and mark resolved values as `inferred`.
3. **Cluster into candidates.** A candidate = one *primary* resource + the *satellites* that reference it:
   - private endpoint + DNS zone group → `private_endpoints`
   - `azurerm_role_assignment` scoped to it → `role_assignments`
   - `azurerm_monitor_diagnostic_setting` targeting it (incl. sub-services like `/blobServices/default`) → `diagnostic_settings`
   - `identity {}` block / user-assigned identity → `managed_identities`
   - `azurerm_management_lock` → `lock`
   - CMK resources → `customer_managed_key`
   - child resources (containers, secrets, subnets, app settings…) → `child_resource`
   Also detect **pattern candidates**: groups of primaries that are always deployed together (e.g. Function App + plan + storage + App Insights + PE). Mark them `kind: pattern`.
4. **Capture attribute decisions.** For each candidate, list security/ops-relevant attributes (SKU, replication, TLS, public network access, shared keys, local auth, HTTPS-only, soft delete/purge protection, zone redundancy, backup, network ACLs, tags). Record `value_kind`, all observed values across instances, and evidence. Record `absent` when an attribute is left to the provider default — this is important.
5. **Capture conventions.** Naming pattern (as a template like `st{app}{env}{nn}`), mandatory tags, `lifecycle` blocks (`ignore_changes`, `prevent_destroy`).
6. **Match to AVM.** Use the Azure MCP Terraform tools (list Azure Verified Modules, get versions, get docs) or the Terraform MCP server to find the matching `Azure/avm-res-*` or `avm-ptn-*` module. Record:
   - `status`: exact / partial / none, latest version, and **gaps** (attributes or satellites the repo uses that the module does not expose).
   - whether the module manages the resource through **azapi** (affects state migration).
   - the provider versions the module requires, compared with the repository's pinned versions; a range that excludes them (for example a major version) is a gap and a migration blocker.
7. **Score.** `duplication_score = instances × satellites`. Note migration observations: the resource type before and after (azurerm → azapi can use `moved` blocks; azapi → azurerm cannot), and provider range mismatches.

# Output
1. `avm-discovery/out/<repo>.candidates.json` — valid against `avm-discovery/schema/candidates.schema.json`.
2. `avm-discovery/out/<repo>.candidates.md` — max 1 page:
   - table: candidate | kind | instances | satellites | AVM match | top gaps
   - "Hard-coded decisions" table (attribute → value → evidence)
   - "Absent / provider-default decisions" list
   - Open questions

Stop after writing the files. Do not refactor code.
