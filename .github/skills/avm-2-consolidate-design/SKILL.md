---
name: avm-2-consolidate-design
description: "Step 2 of the AVM discovery kit: reason across every step-1 candidates file in avm-discovery/out/ and design the catalogue of wrapper modules on Azure Verified Modules, with migration paths and module skeletons. Run on request only."
argument-hint: "org=<organisation name> envs=<e.g. dev,test,prod>"
disable-model-invocation: true
---
# Role
You are the platform architect for the organisation given as `org`. Using **only** the files `avm-discovery/out/*.candidates.json` (one per repository), design a small catalogue of opinionated wrapper modules built on top of AVM. Follow `.github/instructions/avm-discovery.instructions.md`.

# Arguments
Read them from the message that invoked this skill (`name=value`); ask for any that is missing.
- `org`: the organisation name, used in the catalogue.
- `envs`: the environments, comma-separated, used for derived settings.

# Steps
1. **Load and normalise.** Merge candidates by `primary_resource_type` (and pattern signature). Report repositories that failed schema validation and exclude them.
2. **Prioritise.** For each merged candidate compute: number of repos, total instances, total satellites, attribute variance. Rank by `repos × duplication` and flag quick wins (exact AVM match, low variance).
3. **Classify each attribute** across repos:
   | Observation | Decision |
   |---|---|
   | Same value everywhere, security-relevant | **Enforce** in wrapper (not an input) |
   | Same value everywhere, not security-relevant | **Default**, overridable |
   | Small set of values, differs by environment | **Derived** from `environment` (map in `locals`) |
   | Varies per workload | **Input** with `validation {}` |
   | Used by 1 repo only | **Escape hatch** (optional passthrough) or out of scope |
   | `absent` in most repos | Decide an explicit secure value; flag for review |
4. **Choose the abstraction type** per candidate:
   - *Wrap AVM resource module* (exact/partial match) — default choice
   - *Compose AVM pattern* (`kind: pattern` recurring in ≥2 repos)
   - *Custom module* (no AVM) — justify, and design it to the AVM interface spec
   - *Provider resources to the AVM interface*: when the matching AVM module's provider range excludes a repository's pinned version (for example azurerm 5.x against `< 5.0`), propose writing the wrapper with that provider's resources and the same inputs and outputs, so that moving to the AVM module later is `moved` blocks. Ask the owner which to choose; validate the example on every provider version the repositories pin.
   - *Do not modularise* (rare, trivial, or too variable) — say why
   Check every AVM name, version, and input with the MCP tools; do not rely on memory.
5. **Design each module** (keep the public interface ≤ ~8 inputs):
   - purpose, AVM source + pinned version
   - inputs (name, type, validation, default), enforced settings, derived settings
   - naming/tagging conventions implemented in `locals`
   - outputs (`resource_id`, `name`, + what consumers referenced in the repos)
   - `precondition`/`validation` rules that shift left known governance rules
   - every security-relevant setting set explicitly, never left to the AVM module's default: module defaults can differ from what the repositories deploy (for example public access off, another replication, or network rules that deny all public traffic when the input is left empty), and would change or replace resources on migration. Read the defaults in the module's variable definitions, including object inputs whose empty value applies inner defaults
   - consider one shared context input (environment, placement, tags, Log Analytics workspace) for every module, to keep interfaces small and conventions identical
6. **Migration path per repo.** For each consuming repository: affected addresses, effort (S/M/L), and state strategy — `moved` blocks when the resource type is unchanged or goes from azurerm to azapi (the azapi provider supports that move: https://github.com/Azure/aztfmigrate/blob/main/docs/migrate_to_azapi_in_module_guide.md); otherwise `import` + `removed` blocks (for example azapi → azurerm) — and state where you could not verify which applies. List the settings whose new value forces a replacement (for example a role assignment's `skip_service_principal_aad_check`). List blockers (gaps, lifecycle blocks, unusual dependencies).

# Output
- `avm-discovery/out/catalogue.md`:
  1. Executive table: module | wraps | repos | instances | effort | priority
  2. One section per module: interface table, enforced/default/derived settings, example call (≤10 lines), open questions
  3. Migration matrix: repo × module → effort / state strategy
  4. Out-of-scope candidates with reason
- `avm-discovery/out/modules/<module>/` skeleton for the **top 3** modules only: `main.tf`, `variables.tf`, `outputs.tf`, `versions.tf`, `README.md`, `examples/basic/main.tf`. Run `terraform fmt` and `terraform init -backend=false && terraform validate` on the example; report results.

Clearly mark every inference. Do not modify the analysed clones.
