# AGENTS.md — AVM Discovery Kit

This repository is a **public kit**: three GitHub Copilot skills, their shared rules, a JSON schema, a Resource Graph query and an MCP configuration, run from this repository against local clones of anyone's Terraform repositories. Read [README.md](README.md) first.

## Layout

- **Run from here:** the skills (`.github/skills/`), their rules (`.github/instructions/`) and `.mcp.json` sit at the root, so opening this repository loads them; step 1 is given the path of each local clone, wherever it is on the machine. Never require copying the kit into the analysed repositories or another workspace.
- **Outputs** go to `avm-discovery/out/`, git-ignored: they hold resource and subscription IDs and must never be committed.
- **The three skills form a chain:** step 1 writes `avm-discovery/out/<repo>.candidates.json`, valid against `avm-discovery/schema/candidates.schema.json`; step 2 reads only those files; step 3 reads step 2's outputs. A change to the schema or to one step's outputs must be followed through the next steps and the README.
- **Shared rules** live in `.github/instructions/avm-discovery.instructions.md`; each skill points to it instead of repeating it.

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

- The skills name the MCP servers of `.mcp.json` (`azure-mcp`, `terraform`) in their text: rename a server, update the three skills.
- A skill whose `name` differs from its folder name, or contains characters other than lowercase letters, digits and hyphens, silently fails to load (CI checks it).
- The Azure MCP Terraform conftest tools look for `conftest` on the MCP server's own PATH: installed in a user folder, it is reported missing; run `conftest test` directly.
Add a pitfall here every time something bites you, in one line: the symptom, then what to do.
