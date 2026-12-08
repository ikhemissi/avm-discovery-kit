<div align="center">

# AVM Discovery Kit

**Three GitHub Copilot agent-mode prompts that turn existing `azurerm` Terraform repositories into a catalogue of wrapper modules built on Azure Verified Modules, then tune it with Azure Policy.**

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg?style=flat-square)](LICENSE)
[![IaC: Terraform](https://img.shields.io/badge/IaC-Terraform-623CE4?style=flat-square&logo=terraform)](kit/avm-discovery)
[![Modules: AVM](https://img.shields.io/badge/modules-Azure%20Verified%20Modules-0078D4?style=flat-square)](https://azure.github.io/Azure-Verified-Modules/)
[![MCP](https://img.shields.io/badge/MCP-Azure%20%2B%20Terraform-555?style=flat-square)](kit/.vscode/mcp.json)
[![GitHub Copilot](https://img.shields.io/badge/GitHub%20Copilot-agent%20mode-000?style=flat-square&logo=githubcopilot)](kit/.github/prompts)

[**Why**](#why-this-kit) · [**How it works**](#how-it-works) · [**Quick start**](#quick-start) · [**Cost**](#cost) · [**Documentation**](#documentation)

</div>

> **Status:** the three steps have run on two real repositories and one test subscription: 22 candidates, a catalogue with 3 module skeletons that pass `terraform validate`, and a policy-tuning report whose module change passes the `policy-library-avm` rules it targets. The prompts were followed from a coding agent's CLI; running them from VS Code (tool names) is not checked yet. What has been checked, and what has not, is in [the verification table](docs/verification.md).

![Three GitHub Copilot prompts in one VS Code workspace. Step 1 reads a local clone of each Terraform repository and writes its candidates file; step 2 designs the module catalogue from every candidates file; step 3 tunes the modules with the Azure Policy non-compliance export. All three look up the Azure MCP Server and the Terraform MCP server.](docs/overview.svg)

## Why this kit

Teams that write Terraform with `azurerm` repeat the same groups of resources in every repository: a storage account with its private endpoint, its diagnostic settings, its role assignments and its lock. Each copy makes its own choices, often by leaving a setting at the provider default. Moving to Azure Verified Modules (AVM) helps, but somebody still has to find which wrappers the organisation needs, which settings to enforce and which to expose. This cannot be done reliably in one prompt, so the kit splits it into three steps; each step writes a file that the next one reads. Everything runs in one VS Code workspace, on local clones of the repositories.

## What it does

| Step | Prompt | Runs on | Produces |
|---|---|---|---|
| 1 | [`/avm-1-extract-candidates`](kit/.github/prompts/avm-1-extract-candidates.prompt.md) | One local clone, by its path | `avm-discovery/out/<repo>.candidates.json` (valid against [the schema](kit/avm-discovery/schema/candidates.schema.json)) and a one-page `.md` summary |
| 2 | [`/avm-2-consolidate-design`](kit/.github/prompts/avm-2-consolidate-design.prompt.md) | Every step-1 JSON file | `avm-discovery/out/catalogue.md` and module skeletons for the top 3 modules |
| 3 | [`/avm-3-policy-tuning`](kit/.github/prompts/avm-3-policy-tuning.prompt.md) | The catalogue and the policy exports | `avm-discovery/out/policy-tuning.md` and the module changes it recommends |

- **Step 1** groups each main resource with the resources attached to it (private endpoints, diagnostic settings, role assignments, locks, identities, customer-managed keys), named after the standard AVM interfaces. It lists hard-coded values and settings left at the provider default, the matching AVM module and what it lacks, and a `file:line` reference for every claim.
- **Step 2** ranks the candidates across repositories and decides, for each setting, whether the wrapper enforces it, defaults it, derives it from the environment or exposes it as an input with validation. It proposes the module catalogue, a migration plan per repository (`moved` blocks, including from azurerm to the `azapi` resources some AVM modules use, or `import` and `removed` blocks) and the skeletons of the top 3 modules.
- **Step 3** matches Azure Policy non-compliance and assignments to the modules and sorts each finding into one of seven classes: change a default, add a validation rule, restrict an input, make an attached resource mandatory, leave it to a platform remediation policy, propose an exemption, or not addressable in Terraform. It also flags `deny` conflicts and the drift that `modify` and `deployIfNotExists` policies cause.

The [shared rules](kit/.github/instructions/avm-discovery.instructions.md) apply to all three prompts: evidence first, read-only, and AVM module names, inputs and versions checked live through MCP rather than from memory.

## How it works

```mermaid
flowchart LR
    subgraph ws["Discovery workspace"]
        s1["Step 1<br/>extract candidates<br/>(once per clone)"]
        cand[("candidates.json<br/>of every repository")]
        s2["Step 2<br/>design the catalogue"]
        cat[("catalogue.md,<br/>module skeletons")]
        s3["Step 3<br/>tune with policy"]
        nc[("policy-noncompliance.json<br/>from Resource Graph")]
    end
    tf[("Local clones of the<br/>Terraform repositories<br/>(any path)")]
    mcp["Azure MCP Server,<br/>Terraform MCP server:<br/>AVM modules, policies,<br/>plan validation"]
    s1 -->|"reads"| tf
    s1 -->|"writes"| cand
    s2 -->|"reads"| cand
    s2 -->|"writes"| cat
    s3 -->|"reads"| nc
    s3 -->|"reads, then changes"| cat
    s1 & s2 & s3 -->|"looks up"| mcp
```

Each step is a prompt file that GitHub Copilot runs in agent mode in VS Code. The agent reads the local clones, calls the MCP servers for live AVM and policy data, and writes its output under `avm-discovery/out/`.

## What runs where

| Folder | What it holds |
|---|---|
| [`kit/`](kit) | What you copy, as is, to the root of your discovery workspace |
| [`kit/.github/prompts/`](kit/.github/prompts) | The three prompts |
| [`kit/.github/instructions/`](kit/.github/instructions) | The rules shared by the three prompts |
| [`kit/.vscode/mcp.json`](kit/.vscode/mcp.json) | The Azure MCP Server and Terraform MCP server definitions |
| [`kit/avm-discovery/schema/`](kit/avm-discovery/schema) | The JSON schema of the step-1 output |
| [`kit/avm-discovery/queries/`](kit/avm-discovery/queries) | The Resource Graph query that exports non-compliant resources for step 3 |
| [`docs/`](docs) | Decisions, verification, and other tools that help |

## Quick start

Prerequisites:

- VS Code with GitHub Copilot (agent mode and prompt files).
- Local clones of the Terraform repositories to analyse, anywhere on the machine.
- Node.js (for `npx`, which starts the Azure MCP Server) and a container engine for the Terraform MCP server: Docker, or Podman with `docker` replaced by `podman` in `mcp.json`.
- Terraform, for `validate` and `fmt` on the module skeletons of step 2.
- For step 3: the Azure CLI, signed in with read access to the policy state of the scope (for example the *Reader* role).

Steps:

1. **Create the discovery workspace** from the kit; the outputs of the three steps go there:

   ```bash
   mkdir avm-discovery-workspace && cp -r kit/. avm-discovery-workspace/
   cd avm-discovery-workspace && git init && code .
   ```

2. **Start the MCP servers** in VS Code (`MCP: List Servers`): `azure-mcp` and `terraform`.
3. **Check the `tools:` lists** at the top of each prompt against the tool names your VS Code shows; they vary between VS Code versions.
4. **Step 1**, once per clone: run `/avm-1-extract-candidates path=<path to the clone>` in Copilot Chat (agent mode), in a new chat each time. The path is absolute or relative to the workspace (for example `path=../terraform/app-a`); add `repo=<name>` when the folder name is not the repository name. It writes `avm-discovery/out/<repo>.candidates.json` and `.md`. If the agent cannot read a clone, add it as a workspace folder (*File > Add Folder to Workspace*).
5. **Step 2**: run `/avm-2-consolidate-design org=<name> envs=dev,test,prod`.
6. **Step 3**: export the non-compliant resources, then run `/avm-3-policy-tuning scope=<management group or subscription id>`:

   ```bash
   az graph query -q "$(cat avm-discovery/queries/policy-noncompliance.kql)" \
     --management-groups <management-group-id> --first 1000 -o json \
     > avm-discovery/out/policy-noncompliance.json
   ```

## Design notes

- **One file per step, checked by a schema.** Step 2 reads only the step-1 JSON files, so each repository is scanned in its own chat, with its own context, and every step's input can be reviewed. ([D2](docs/DECISIONS.md))
- **Local clones, one workspace.** Step 1 reads each clone where it is, by its path: nothing is installed in or committed to the analysed repositories, and no remote agent needs access to them. ([D8](docs/DECISIONS.md))
- **AVM names and versions come from live lookups.** Module names, inputs and versions change; the prompts must check them with the MCP tools instead of relying on the model's memory. ([D3](docs/DECISIONS.md))
- **Read-only.** The prompts never apply, import or move state; migration is proposed, not run. ([D4](docs/DECISIONS.md))
- **State migration is decided per module.** `moved` blocks work when the resource type stays the same, and from azurerm to `azapi`, which some AVM modules use; other changes need `import` and `removed` blocks. ([D9](docs/DECISIONS.md))
- **Security settings are explicit in every wrapper.** AVM module defaults can differ from what the repositories deploy; a wrapper that relies on them would change resources on migration. ([D10](docs/DECISIONS.md))

## Tech stack

| Technology | Role | Version (2026-12-08) |
|---|---|---|
| GitHub Copilot in VS Code | Runs the prompts in agent mode | Prompt files with `agent: agent` front matter |
| [Azure MCP Server](https://learn.microsoft.com/en-us/azure/developer/azure-mcp-server/tools/azure-terraform) | AVM lists, versions and docs; Terraform export; policy validation with `policy-library-avm`; policy assignments | `@azure/mcp@latest` |
| [Terraform MCP server](https://developer.hashicorp.com/terraform/mcp-server) | Live provider and module documentation from the Terraform Registry | `hashicorp/terraform-mcp-server` (latest image) |
| [Azure Resource Graph](https://learn.microsoft.com/en-us/azure/governance/policy/samples/resource-graph-samples) | Exports non-compliant resources (`PolicyResources`) | Azure CLI `az graph` |
| [Azure Verified Modules](https://azure.github.io/Azure-Verified-Modules/) | The modules the wrappers build on | Checked live by each run |

## Documentation

| Document | Content |
|---|---|
| [Decisions](docs/DECISIONS.md) | Each design choice and why |
| [Verification](docs/verification.md) | What was checked, how and when |
| [Other tools that help](docs/tools.md) | MCP servers, agents and examples that complement the kit |
| [Security](SECURITY.md) | How to report a vulnerability, and how to use the kit safely |
| [AGENTS.md](AGENTS.md) | How the kit is built, for people and coding agents |

## Versions and preview notes

Observed on 2026-12-08:

- Tool names in the prompts' `tools:` lists (`azure-mcp/*`, `terraform/*`, `search`, `read`, `edit`, `execute`) depend on the VS Code version and on the server names in `mcp.json`.
- `mcp.json` starts the latest versions of both MCP servers; pin them when you need repeatable runs.
- VS Code runs prompt files (`.prompt.md`) and reads `.vscode/mcp.json` in its Local harness, which the [VS Code documentation](https://code.visualstudio.com/docs/agents/run/agent-harnesses) lists for removal by February 2027. Its Copilot harness loads skills and reads MCP servers from a workspace-root `.mcp.json`; select **Local** as the session target to run the prompts as they are.

## Clean up

The kit creates no Azure resources. Nothing is installed in the analysed repositories: delete the discovery workspace when you no longer need it.

## Cost

The kit deploys nothing in Azure. Each run uses GitHub Copilot requests, depending on your plan and the model you choose.

## License

[MIT](LICENSE)
