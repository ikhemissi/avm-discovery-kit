# Security

This repository is a kit of agent skills and configuration, provided as is, under the [MIT licence](LICENSE).

## Reporting a vulnerability

Please do not report security issues in a public issue. Report them privately on GitHub instead: on this repository's **Security** tab, choose **Report a vulnerability**. Describe what you found, how to reproduce it and what it affects.

## Using the kit safely

- The skills are read-only by design: they must not run `terraform apply`, `import` or `state` commands, nor change Azure resources. Review what the agent proposes before approving a command.
- Outputs under `avm-discovery/out/` must not contain secrets: the skills redact keys, connection strings and SAS tokens, but check the files before committing them.
- The policy export and step 3 read data about your Azure estate (resource IDs, tags, policy assignments): keep those outputs in private repositories.
- `kit/.vscode/mcp.json` starts the latest versions of the MCP servers; pin them if your organisation reviews tool versions.
