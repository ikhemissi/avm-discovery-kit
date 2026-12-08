# Decisions

Choices made for this kit, and why. Newest last; a decision that changes is superseded by a new line, not rewritten.

| # | Date | Decision | Why |
|---|---|---|---|
| D1 | 2026-12-08 | What users copy lives in `kit/`, laid out as it must be at the root of their repository. | One `cp -r kit/. <repo>/` installs it, and the kit's own CI and documentation never end up in the target repositories. |
| D2 | 2026-12-08 | Three prompts chained through files: step 1 writes one JSON file per repository, checked by [a schema](../kit/avm-discovery/schema/candidates.schema.json); steps 2 and 3 read only those files. | One prompt cannot reliably scan many repositories, design modules and reconcile policy at once; files let each repository be scanned separately, in its own chat, and make every step's input reviewable. |
| D3 | 2026-12-08 | AVM module names, inputs and versions are always looked up live with the [Azure MCP Server Terraform tools](https://learn.microsoft.com/en-us/azure/developer/azure-mcp-server/tools/azure-terraform) or the [Terraform MCP server](https://developer.hashicorp.com/terraform/mcp-server). | They change over time; a model's memory of them goes stale. |
| D4 | 2026-12-08 | The prompts are read-only: no `apply`, `import` or `state` commands, no changes to Azure resources. | Discovery runs on production repositories; migration is a separate, reviewed change. |
| D5 | 2026-12-08 | The state strategy (`moved` blocks, or `import` and `removed` blocks) is decided per module in step 2. | `moved` blocks need the same resource type before and after; some AVM modules manage resources through `azapi`, so a move from `azurerm` changes the type. |
| D6 | 2026-12-08 | Step 3 sorts each policy finding into one of seven classes (A to G) before changing a module. | Only some findings belong in the module (defaults, validation, inputs, attached resources); the rest are platform remediation, exemptions or out of Terraform's reach, and must not be duplicated in modules. |
| D7 | 2026-12-08 | Every Terraform repository is cloned locally under `repos/<name>/` of one discovery workspace, where the kit is installed once; step 1 reads the clone directly. | The repositories can be cloned locally, so no cloud agent or remote access is needed; nothing is installed in or committed to the analysed repositories, and step 2 finds every step-1 file in place. Supersedes the per-repository installation of D1. |
| D8 | 2026-12-08 | Step 1 takes the path of a local clone (absolute, or relative to the workspace) instead of a fixed `repos/<name>/` folder. | The clones already exist somewhere on the machine; pointing to them avoids moving or re-cloning them. Supersedes the `repos/` location of D7. |
