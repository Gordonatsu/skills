---
name: scaffold-repo
description: Bring a software repository to the standard agent-ready layout — docs, specs, agent config, design and governance sections — by auditing what exists, agreeing a pruned tree, then creating and relocating files. Use when asked to "organise this repo", "scaffold this repo", "template this project", "set up AGENTS.md and specs/", "this repo is a mess", or when a new code project has no agent layer yet.
argument-hint: [repo-path]
---

# scaffold-repo

Lay an agreed repo structure over a codebase without silently destroying what is already there.

The template is a starting point, not a law. Every section is conditional on the project, and
nothing is written until the audit and the proposal have been agreed.

## Hard rules

- Audit before acting. No file is created, moved, renamed or overwritten until the approved
  proposal exists.
- Software repositories only. A folder with no code, manifest, tests or build system is out of
  scope — say so and stop rather than scaffolding a documents workspace.
- Never overwrite without an explicit yes for that file. Never move or rewrite anything under
  `src/`, `lib/`, `app/`, `tests/` or equivalent — those are relocated as whole directories only,
  and only with approval.
- No commits, no pushes. Leave the working tree dirty and report it.
- Only the agent config directory of the host running the skill, never a mirror set for other
  tools.

## The canonical tree

`.<agent>` is the current host: `.qoder/` for Qoder, `.claude/` for Claude Code, and so on.
Bracketed sections are conditional — present only when the inference step says the project needs
them.

```
my-project/
├── AGENTS.md                       # cross-agent entry point: commands, layout, rules
├── README.md                       # human onboarding
├── .<agent>/                       # config, reusable skills, slash commands for this host
│   ├── settings.json               # permissions, hooks, MCP config
│   ├── commands/                   # repeatable workflow prompts
│   └── skills/<name>/SKILL.md      # on-demand task instructions
├── .mcp.json                       # MCP server definitions (if any MCP server is configured)
├── docs/
│   ├── architecture.md             # system design, module boundaries
│   ├── adr/                        # why a choice was made, one file per decision
│   └── [api.md]                    # only for a real public or partner API surface
├── specs/
│   ├── constitution.md             # non-negotiable security, style, compliance rules
│   ├── active/<feature>/{spec,plan,tasks}.md
│   └── archive/                    # completed specs, kept for context
├── [design/]                       # design/, brand/, content/ for projects with a visual layer
│   ├── DESIGN.md                   # one file covering the whole design layer by default
│   └── [tokens.css] [moodboard/]   # only when one file genuinely cannot hold it
├── [evals/]                        # test_cases.json + harness — only where an LLM is in the loop
├── [scripts/]                      # dev/task automation; [Makefile|justfile], [Dockerfile]
├── src/
├── tests/
├── .github/workflows/ci.yml        # only if CI exists or is agreed
├── .env.example                    # only if the code reads environment variables
├── .gitignore
└── [LICENSE] [SECURITY.md] [CONTRIBUTING.md] [CODEOWNERS]   # governance, when warranted
```

## Workflow

### 1. Audit

From the repo root, gather state before judging it:

```bash
git rev-parse --is-inside-work-tree        # scope gate: is this even a repo
git status --porcelain                     # note uncommitted work before touching anything
git ls-files | head -200                   # tracked layout (use ls/find if untracked)
cat package.json pyproject.toml go.mod Cargo.toml 2>/dev/null | head -80
```

Then classify each canonical path as **present**, **partial** (exists, wrong shape or name),
**missing**, or **conflicting** (something unrelated occupies the slot). Record the evidence line,
not a guess. Note any secrets already committed — the audit is the moment to raise that, not the
apply step.

### 2. Infer, then grill only the gaps

Decide each conditional section from repo evidence first:

| Signal | Inference |
| --- | --- |
| UI framework, CSS, image or font assets, `public/` | `design/` applies; `DESIGN.md` required |
| Any LLM call, prompt file, model config, agent code | `evals/` applies, `specs/` is load-bearing |
| Read of `process.env`, `os.getenv`, config files | `.env.example` applies |
| Existing CI, linter, formatter config | `.github/workflows/` and the rules section of `AGENTS.md` are real |
| Manifest declares a license, or the repo is public | `LICENSE` applies |
| Auth, payments, PII, or an externally reachable API | `SECURITY.md`, `docs/api.md`, and a strict `specs/constitution.md` apply |
| Deployment descriptor (`Dockerfile`, IaC, compose) | `scripts/` and an infra entry apply |
| No evidence either way | grill it |

Invoke the `grill-me` skill for every undecided or expensive choice — one question at a time,
concrete options, never a guess. Typical gaps: which sections to drop, what belongs in the rules
section of `AGENTS.md`, which directories are off-limits, whether an existing non-conforming
directory gets moved or left alone.

Infer commands and layout for `AGENTS.md` and `README.md` from the manifests and CI you read;
confirm the **rules** section with the user rather than inventing it.

### 3. One file per topic

Create a directory only when at least one file will have real content in it — never an empty
directory, and no `.gitkeep` unless the user asks. Split a topic into multiple files only on a
stated reason: it exceeds roughly 300 lines, it needs a separate audience, or it is versioned or
deployed separately. Otherwise one file holds the whole topic. Prefer adding a heading to the
existing file over adding a file.

### 4. Review as a lavish artifact

Build the proposal as a Lavish artifact showing the current tree and the proposed tree side by
side, with per-section rationale and every path tagged create, move, rename, keep or skip. Carry
the Approve all / Approve with notes / Keep editing control and follow the approval loop in the
installed `lavish` skill's `references/approval-loop.md`: republish and name each round, report what
was fixed and skipped with stable item IDs, and keep `Keep editing` on the same live session.

No commit and no claim of completion until an Approve option is chosen. Before any commit in a repo
that holds artifact output, confirm the artifact directory is ignored.

### 5. Apply

Work through the approved list top to bottom.

```bash
mkdir -p specs/active docs/adr design          # create agreed directories
git mv old/path new/path                       # tracked moves preserve history
mv old/path new/path                           # untracked files
```

Write deep content for the agent-layer files (below) and shallow content everywhere else — a title
line and nothing more. Report per file: created, moved, kept as-is, skipped, plus the reason for any
approval you did not get.

### 6. Verify, then stop

```bash
git status --short
find . -maxdepth 2 -not -path './node_modules/*' -not -path './.git/*' | sort | head -60
```

Confirm the applied tree matches the approved proposal exactly, that no tracked file vanished
without a rename entry in `git status`, and that no source or test file was modified. Then stop:
report what remains for a human to fill in. Do not start populating specs, writing architecture
prose, or committing.

## Deep files

Skeletons; replace bracketed text with what the repo actually shows. Keep them short — an
`AGENTS.md` nobody rereads is worse than none.

### AGENTS.md

```markdown
# <project name>
<One or two sentences: what this is, who runs it, what an agent must know first.>

## Commands
Build, test, lint, typecheck, run-locally — copied from the real manifests and CI, not invented.

## Layout
The directories that exist, one line each.

## Conventions
Naming, file placement, comment and style expectations the contributor must follow.

## Boundaries
Never touched: <paths>. Requires asking first: <migrations, deletes, secrets, deploys, spend>.

## Spec workflow
Where work starts: read specs/constitution.md, then specs/active/<feature>/{spec,plan,tasks}.md.
Completed specs move to specs/archive/ with their PR or commit reference.
```

### specs/constitution.md

Non-negotiable rules only, each one testable: security constraints, dependency policy, data
handling, style prohibitions, compliance scope. Write "never X because Y", not "prefer X".

### docs/adr/NNNN-title.md

```markdown
# <decision title>
Date · Status (proposed | accepted | superseded by NNNN)
## Context · Decision · Consequences · Alternatives rejected
```

### design/DESIGN.md

One file covering palette, type scale, spacing, component rules, voice, and the assets directory
map, with links out to any source files rather than duplicating them.

## Shallow files

`docs/architecture.md`, `README.md`, `specs/active/<feature>/`, `evals/test_cases.json`,
`scripts/`, governance files: create with a single title line, or only on request. `AGENTS.md` and
`specs/constitution.md` are the two files worth arguing about; everything else can be filled later.
