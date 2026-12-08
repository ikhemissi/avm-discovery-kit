# Other tools that help

Tools that complement the kit, checked on 2026-12-08.

| Tool | How it helps | Fit with the kit |
|---|---|---|
| [Azure MCP Server: Terraform tools](https://learn.microsoft.com/en-us/azure/developer/azure-mcp-server/tools/azure-terraform) | Lists AVM modules, their versions and documentation; exports Azure resources to Terraform; validates a Terraform workspace or plan against [`policy-library-avm`](https://github.com/Azure/policy-library-avm) with conftest | Main tool: steps 1 to 3 rely on it |
| [Azure MCP Server: Policy tools](https://learn.microsoft.com/en-us/azure/developer/azure-mcp-server/tools/azure-policy) | Lists policy assignments with their definitions, effects and parameters | Input of step 3 |
| [Terraform MCP server](https://developer.hashicorp.com/terraform/mcp-server) (HashiCorp) | Live provider and module documentation from the Terraform Registry, and from a private registry with HCP Terraform or Terraform Enterprise | Second source for AVM lookups |
| [awesome-copilot: AVM Terraform instructions](https://awesome-copilot.github.com/instruction/azure-verified-modules-terraform/) and [agent](https://github.com/github/awesome-copilot/blob/main/agents/azure-verified-modules-terraform.agent.md) | Ready-made instructions and a custom agent for writing Terraform with AVM | Useful when building the wrapper modules after step 2 |
| [awesome-copilot: `azure-policy-analyzer` agent](https://github.com/github/awesome-copilot/blob/main/agents/azure-policy-analyzer.agent.md) | Analyses policy compliance against security frameworks (MCSB, NIST, CIS and others) and returns a risk report | A broader compliance view next to step 3 |
| [awesome-copilot: `azure-iac-exporter` agent](https://github.com/github/awesome-copilot/blob/main/agents/azure-iac-exporter.agent.md) | Exports existing Azure resources to IaC (Bicep, ARM, Terraform, Pulumi) using Resource Graph and ARM calls | For resources created outside Terraform, before step 1 |
| [GitHub Copilot cloud agent with Azure MCP](https://learn.microsoft.com/en-us/azure/developer/azure-mcp-server/how-to/github-copilot-cloud-agent) | One issue per repository; the agent opens a pull request; the `azd coding-agent` extension sets up the Azure connection | Running step 1 on many repositories |
| [Community example: Terraform module agents and skills](https://thomasthornton.cloud/building-better-azure-terraform-modules-with-github-copilot-agents-and-skills/) | A Terraform module-expert agent and skills built on the Azure MCP Terraform best-practices tool | Ideas for turning the prompts into agents and skills |
