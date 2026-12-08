# AGENTS.md — AVM Discovery Kit

This repository is a **public kit**: three GitHub Copilot prompts, their shared rules, a JSON schema, a Resource Graph query and an MCP configuration, for anyone to copy into a discovery workspace that reads local clones of their Terraform repositories. Read [README.md](README.md) first.

## Layout

- **`kit/` is the product:** everything in it is copied as is to the root of a user's discovery workspace (`cp -r kit/. <workspace>/`), and step 1 is given the path of each local clone of a Terraform repository, wherever it is on the machine. Paths inside it (`avm-discovery/out/`, `.github/instructions/…`) are relative to that root, not to this repository. Keep anything about this repository (CI, docs) out of `kit/`.
- **The three prompts form a chain:** step 1 writes `avm-discovery/out/<repo>.candidates.json`, valid against `kit/avm-discovery/schema/candidates.schema.json`; step 2 reads only those files; step 3 reads step 2's outputs. A change to the schema or to one step's outputs must be followed through the next steps and the README.
- **Shared rules** live in `kit/.github/instructions/avm-discovery.instructions.md`; each prompt points to it instead of repeating it.

## How the kit is kept

- **The README is the product page:** keep its order and keep it true: it states only what [the verification table](docs/verification.md) shows, or says "expected" and why.
- **Decisions:** every design choice a reader could question gets a numbered line in [docs/DECISIONS.md](docs/DECISIONS.md) (date, decision, why). A decision that changes is superseded by a new line, not rewritten.
- **Verification:** every check is recorded in [docs/verification.md](docs/verification.md) (what, how, result with its date).
- **Grounded claims:** link the source of every product fact (tool, feature, version); mark what was not checked as an assumption. AVM module names, inputs and versions are never written from memory.
- **Report as you go:** end every turn that did work with four lines: *done*, *running* (with its time limit), *next* (with an estimate) and *needs you*, or nothing.

## Rules

- **This repository is public.** Never commit secrets, tenant, subscription or management group IDs, e-mail addresses, customer names or internal links; use placeholders such as `<management-group-id>`.
- **Neutral wording:** describe products factually, with dates and versions; no verdicts, no claims the repository does not show.
- **Commits:** conventional commits (`feat(kit): …`, `fix(kit): …`, `docs: …`), ending with the trailer `Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com>`.
- **CI** (`.github/workflows/ci.yml`) stays green; each job runs locally with the commands it shows.

## Known pitfalls

If `.fast-start/pitfalls.md` exists (local only, git-ignored: never commit, copy or quote it), read it before changing the kit.

- Tool names in a prompt's `tools:` list depend on the VS Code version and on the server names in `kit/.vscode/mcp.json` (`azure-mcp`, `terraform`): rename a server, rename its tools in the three prompts.
- The Azure MCP Terraform conftest tools look for `conftest` on the MCP server's own PATH: installed in a user folder, it is reported missing; run `conftest test` directly.
- VS Code's Copilot harness does not load `.prompt.md` files nor read `.vscode/mcp.json` (Local harness only, removal planned February 2027): run the prompts in a Local session, or convert them to skills and `.mcp.json`.
Add a pitfall here every time something bites you, in one line: the symptom, then what to do.
