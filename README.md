# skills

Two kinds of skill live here. Three decision gates force a decision before an
irreversible step — writing the spec, landing a risky change, shipping. The other
forty-nine are reference tools: twelve working toolkits, thirty-six review
instruments you point at a design, an API or the source code itself, and one
procedure that lays an agreed structure over a repository.

Built on the [Agent Skills](https://agentskills.io) open standard, so they work in
any coding agent that reads a `SKILL.md` folder.

## At a glance

| Set | Skills | When it runs |
| --- | --- | --- |
| Decision gates | 3 | Before the irreversible step |
| Security design reviews | 14 | During a design or architecture review |
| API security reviews | 10 | Against a specified or running API |
| Code security reviews | 12 | Against the source code itself |
| Toolkits | 12 | Only when you ask |
| Repo setup | 1 | Once, when a repo needs its agent layer |

## Install

A skill is just a folder. Copy it where your agent looks:

```bash
git clone --depth 1 https://github.com/Gordonatsu/skills.git
cp -r skills/skills/productivity/grill-me-till-prd ~/.qoder/skills/
cp -r skills/skills/expert-programmer/expert-debugging ~/.qoder/skills/
```

Each agent loads skills from its own root — Claude Code reads `~/.claude/skills/`, and
any agent that follows the Agent Skills standard uses the same one-folder-per-skill
layout. Restart the session or reload skills after copying.

## Decision gates

Each one makes a decision be made and recorded *before* the thing that would make
it expensive to change your mind.

| Skill | Description |
| --- | --- |
| [grill-me-till-prd](skills/productivity/grill-me-till-prd) | Asks you one question at a time until the idea is clear, then writes your answers into a PRD before any build starts. |
| [risky-changes](skills/engineering/risky-changes) | Makes you list what could break, how to roll back, and a go/no-go before a risky change lands. |
| [build-review-ship](skills/engineering/build-review-ship) | Builds your change, then sends it through independent reviewers with scored findings and approval gates before shipping. |

## Repo setup

Not a gate and not a review instrument: a one-off procedure that lays an agreed
structure over a codebase. It audits what already exists, proposes a pruned tree,
and only then creates and relocates files — deep skeletons for the agent-layer
files, a title line for everything else, never an unapproved overwrite.

| Skill | Description |
| --- | --- |
| [scaffold-repo](skills/engineering/scaffold-repo) | Brings a software repo to the standard agent-ready layout — docs, specs, agent config, design, governance — after an audit you approve. |

## Security design reviews

Fourteen skills extracted from Ross Anderson, *Security Engineering* (Wiley, 3rd
edition, 2020). These are review instruments: each one walks a design or a codebase
against the failure modes that have actually broken systems, and names the
assumption each failure breaks.

They carry no `disable-model-invocation`, so the main agent and a reviewing agent
can both reach them. Nine carry a `references/` folder for the attack catalogues
and case studies; the other five are single files. None cite the book — they are
written as operational procedures, not as annotated extracts.

| Skill | Description |
| --- | --- |
| [security-design-frame](skills/security-expert/security-design-frame) | A four-part test for whether a security control is real protection or just paperwork. |
| [protection-goal-prioritisation](skills/security-expert/protection-goal-prioritisation) | Decide what is worth protecting and how much effort it deserves. |
| [usable-security-review](skills/security-expert/usable-security-review) | Check whether real users can get through your login and account recovery safely. |
| [auth-protocol-review](skills/security-expert/auth-protocol-review) | Attack your login and token handshakes the way an attacker would. |
| [crypto-usage-review](skills/security-expert/crypto-usage-review) | Check that encryption is used correctly, not just that it is used. |
| [access-control-review](skills/security-expert/access-control-review) | Check who is allowed to do what, and find the gaps that let people overstep. |
| [distributed-failure-review](skills/security-expert/distributed-failure-review) | Find security problems caused by timing, retries, ordering and partial failure. |
| [inference-control-review](skills/security-expert/inference-control-review) | Test whether "anonymous" data can still reveal who people are. |
| [ledger-integrity-design](skills/security-expert/ledger-integrity-design) | Check that money and records cannot be created, lost or quietly changed. |
| [dual-control-design](skills/security-expert/dual-control-design) | Make sure the riskiest actions need more than one person or key. |
| [biometric-system-review](skills/security-expert/biometric-system-review) | Judge whether a fingerprint, face or voice check actually proves identity. |
| [side-channel-review](skills/security-expert/side-channel-review) | Find secrets leaking through timing, power, sound or other side effects. |
| [privacy-and-data-protection](skills/security-expert/privacy-and-data-protection) | Check what personal data you collect, why you keep it and how long for. |
| [dependability-metrics](skills/security-expert/dependability-metrics) | Understand what testing can and cannot prove about reliability and safety. |

## API security reviews

Ten skills extracted from Corey J. Ball, *Hacking APIs* (No Starch Press, 2022). Same
shape as the security reviews above — review instruments, auto-invocable so both the
main agent and the Security Auditor can reach them. Six carry a `references/` folder
for the attack catalogues; four are single files.

They work at request level rather than design level, which is why they sit beside the
Anderson set rather than inside it: the Anderson skills ask whether a control is sound,
these ask what an endpoint does when it is called the wrong way.

| Skill | Description |
| --- | --- |
| [api-authentication-review](skills/security-expert/api-authentication-review) | Test how API tokens are created, stored and checked, and how easily they break. |
| [api-mass-assignment](skills/security-expert/api-mass-assignment) | Check whether a caller can set fields they should not be allowed to control. |
| [api-data-exposure-review](skills/security-expert/api-data-exposure-review) | Find APIs that return more data than the caller should see. |
| [api-injection-review](skills/security-expert/api-injection-review) | Find places where input changes the query, command, request or page it lands in. |
| [api-input-fuzzing](skills/security-expert/api-input-fuzzing) | Send malformed and hostile input to find crashes, errors and leaks. |
| [api-security-misconfiguration](skills/security-expert/api-security-misconfiguration) | Catch insecure defaults: headers, methods, debug pages, uploads and cross-origin policy. |
| [api-rate-limit-review](skills/security-expert/api-rate-limit-review) | Check that limits exist, apply everywhere, and cannot be bypassed. |
| [api-attack-surface-inventory](skills/security-expert/api-attack-surface-inventory) | List every endpoint, version and host an attacker could discover. |
| [api-business-logic-review](skills/security-expert/api-business-logic-review) | Find rules the API states but does not enforce. |
| [graphql-security-review](skills/security-expert/graphql-security-review) | Check who can query which fields, and stop expensive or abusive queries. |

A later pass added two catalogues: `api-injection-review/references/ssrf-and-deserialisation.md`
(SSRF, XXE and unsafe deserialisation — practice, not book material) and
`ledger-integrity-design/references/payment-implementation.md`. Both sit in skills that
already carried a `references/` folder, so the counts above still hold. Secrets reviews
route to `secrun-qoder-plugin`'s `secret-scan`. Domains 8 (client-side and platform) and
10 (supply chain and DevSecOps) still need a source of their own — the code set below
later gave domain 8 its platform half, but the client-side half of that domain and all of
domain 10 remain uncovered.

## Code security reviews

Twelve skills extracted from Mark Dowd, John McDonald and Justin Schuh, *The Art of
Software Security Assessment* (Addison-Wesley, 2007). Same shape as the two sets above —
review instruments, auto-invocable so both the main agent and the Security Auditor can
reach them. Three carry a `references/` folder; nine are single files.

They work at code level rather than design or request level: the Anderson skills ask
whether a control is sound, the API skills ask what an endpoint does when it is called
the wrong way, and these ask what the source does with a value it should not have trusted.

| Skill | Description |
| --- | --- |
| [code-audit-process](skills/security-expert/code-audit-process) | Run a source review as a process: scope it, cycle through plan, work and reflect, and pick a reading strategy. |
| [program-structure-review](skills/security-expert/program-structure-review) | Audit functions, variables, loops and memory management for the small mistakes that become bugs. |
| [memory-corruption-review](skills/security-expert/memory-corruption-review) | Find buffer overflows and judge what each one actually lets an attacker do. |
| [c-language-vulnerability-review](skills/security-expert/c-language-vulnerability-review) | Catch the C conversions and arithmetic that quietly turn a safe-looking length into a wrong one. |
| [string-metacharacter-review](skills/security-expert/string-metacharacter-review) | Check string handling, delimiters, escaping and encoding for inputs that change meaning. |
| [concurrency-state-review](skills/security-expert/concurrency-state-review) | Find races, deadlocks and unsafe signal handling inside one process. |
| [operational-security-review](skills/security-expert/operational-security-review) | Review the deployment: what is exposed, what it ships with, and what the host and network do around it. |
| [unix-privilege-file-review](skills/security-expert/unix-privilege-file-review) | Audit setuid programs, permissions, links, temporary files and file races on UNIX. |
| [unix-process-ipc-review](skills/security-expert/unix-process-ipc-review) | Audit process creation, inherited descriptors and environment, IPC and RPC on UNIX. |
| [windows-platform-security-review](skills/security-expert/windows-platform-security-review) | Audit Windows objects, tokens, ACLs, DLL loading, pipes, RPC and COM against the platform's own model. |
| [network-application-protocol-review](skills/security-expert/network-application-protocol-review) | Audit a protocol or file-format parser, including ASN.1 and DNS. |
| [network-protocol-review](skills/security-expert/network-protocol-review) | Audit packet parsing, fragmentation, TCP state and firewall behaviour. |

Two existing skills were enriched rather than duplicated. `security-design-frame` gained
`references/vulnerability-classes.md` (the design, implementation and operational classes
and the six common threads) and `references/threat-modelling.md` (the five-phase
procedure), and `access-control-review` now points at `memory-corruption-review` from its
failure-catalogue step. The book's two web chapters did not become skills: the API set
already covers the executable parts at request level, so that material stays in `raw/`.

## Toolkits

Twelve skills extracted from Andrew Hunt and David Thomas, *The Pragmatic
Programmer* (Addison Wesley, 1999). Unlike the decision gates, these do not sit in
front of an irreversible step — they are working toolkits: named frameworks, the
test that detects a violation, and the remedy that follows. Every one carries
`disable-model-invocation: true`, so it runs only when you ask for it.

| Skill | Description |
| --- | --- |
| [expert-debugging](skills/expert-programmer/expert-debugging) | A step-by-step method for finding a bug's real cause instead of guessing. |
| [design-by-contract](skills/expert-programmer/design-by-contract) | Write down what each function expects and promises, and fail fast when a contract is broken. |
| [tracer-bullets-and-prototypes](skills/expert-programmer/tracer-bullets-and-prototypes) | Build one thin end-to-end path first so you learn where the hard parts really are. |
| [expert-estimating](skills/expert-programmer/expert-estimating) | A repeatable way to estimate work, say it honestly, and refine it as you learn more. |
| [ruthless-testing](skills/expert-programmer/ruthless-testing) | What to test, how to write tests that catch real bugs, and how to test the tests themselves. |
| [refactoring-discipline](skills/expert-programmer/refactoring-discipline) | Clean up code in small verified steps, and know when "good enough" is good enough. |
| [dry-orthogonality-review](skills/expert-programmer/dry-orthogonality-review) | Spot duplicated knowledge and tangled parts so a change in one place stays in one place. |
| [decoupled-architecture](skills/expert-programmer/decoupled-architecture) | Keep modules from knowing too much about each other, so changes don't ripple. |
| [expert-toolchain](skills/expert-programmer/expert-toolchain) | The basics that multiply your speed: plain text, the shell, one good editor, version control, automation. |
| [expert-teams](skills/expert-programmer/expert-teams) | Keep teams and codebases healthy: organise around features, fix small problems before they spread. |
| [expert-delivery](skills/expert-programmer/expert-delivery) | Build documentation in from the start, write clearly, and deliver a little more than promised. |
| [expert-craft](skills/expert-programmer/expert-craft) | Own your work, keep learning, and communicate with intent. |

## Layout

```
skills/
├── productivity/
│   └── grill-me-till-prd/
├── engineering/
│   ├── build-review-ship/
│   ├── risky-changes/
│   └── scaffold-repo/
├── expert-programmer/
│   ├── expert-debugging/
│   ├── expert-estimating/
│   ├── expert-craft/
│   ├── expert-teams/
│   ├── expert-delivery/
│   ├── expert-toolchain/
│   ├── design-by-contract/
│   ├── tracer-bullets-and-prototypes/
│   ├── ruthless-testing/
│   ├── refactoring-discipline/
│   ├── dry-orthogonality-review/
│   └── decoupled-architecture/
└── security-expert/
    ├── security-design-frame/
    ├── protection-goal-prioritisation/
    ├── usable-security-review/
    ├── auth-protocol-review/
    ├── crypto-usage-review/
    ├── access-control-review/
    ├── distributed-failure-review/
    ├── inference-control-review/
    ├── ledger-integrity-design/
    ├── dual-control-design/
    ├── biometric-system-review/
    ├── side-channel-review/
    ├── privacy-and-data-protection/
    ├── dependability-metrics/
    ├── api-authentication-review/
    ├── api-mass-assignment/
    ├── api-data-exposure-review/
    ├── api-injection-review/
    ├── api-input-fuzzing/
    ├── api-security-misconfiguration/
    ├── api-rate-limit-review/
    ├── api-attack-surface-inventory/
    ├── api-business-logic-review/
    ├── graphql-security-review/
    ├── code-audit-process/
    ├── program-structure-review/
    ├── memory-corruption-review/
    ├── c-language-vulnerability-review/
    ├── string-metacharacter-review/
    ├── concurrency-state-review/
    ├── operational-security-review/
    ├── unix-privilege-file-review/
    ├── unix-process-ipc-review/
    ├── windows-platform-security-review/
    ├── network-application-protocol-review/
    └── network-protocol-review/
```

One directory per skill, named after the skill. `SKILL.md` is the entry point; a
skill may also carry `references/`, `scripts/` or `assets/` beside it. The three
review sets — design, API, code — share `security-expert/`; the sections earlier in
this file group them by source and level, not by directory.

`raw/` holds extracted material that is deliberately **not** installed: skills built
from a source but not selected for the live set, kept so they can be promoted later
without redoing the work. Nothing under it should be copied into an agent's skills
directory by default.

## Lineage

`grill-me-till-prd` extends Matt Pocock's [`grill-me`](https://github.com/mattpocock/skills)
with a PRD output convention, a fifteen-section document anatomy and an explicit rule
for handling "I don't know" answers.

The twelve `expert-programmer` skills come from Andrew Hunt and David Thomas, *The
Pragmatic Programmer* (Addison Wesley, 1999). Framework names, tests and Tip wording
are theirs; examples are modernised from the 1999 originals. Each reference file cites
its section and Tip number.

The fourteen design-review skills come from Ross Anderson, *Security Engineering*
(Wiley, 3rd ed., 2020); framework, attack and failure names are his. They cite nothing
by design — each is an operational procedure, not an extract, so the book stays the
reference. Exception: `ledger-integrity-design/references/payment-implementation.md` is
payment practice, not Anderson.

The ten `api-*` and GraphQL skills come from Corey J. Ball, *Hacking APIs* (No Starch
Press, 2022), rewritten from pentest workshop to review instrument: what to check, how
it fails, how to fix it. Attack names (BOLA, BFLA, the none attack, algorithm switch,
blind mass assignment, wide and deep fuzzing) are the book's. They cite nothing, like
the Anderson set. One catalogue, `api-injection-review/references/ssrf-and-deserialisation.md`,
is practice rather than extract: the book never mentions SSRF, deserialisation or
webhooks.

The twelve code-review skills come from Mark Dowd, John McDonald and
Justin Schuh, *The Art of Software Security Assessment: Identifying and Preventing
Software Vulnerabilities* (Addison-Wesley, 2007). The strategy names (CC1–CC5, CP1–CP6,
DG1–DG4), the audit-log and scorecard formats, and the attack and failure names are the
authors' own. The skill bodies cite nothing, like the two sets above; the three
`references/` files name the chapter and section each block came from. A browsable
chapter library for the book is kept outside this repo.

`scaffold-repo` is not extracted from a source. Its canonical tree is the author's own
standing repo template — AGENTS.md, the agent config directory, `docs/adr/`, the
`specs/` constitution-active-archive trio, `evals/` — with three conditional sections added:
a design and content layer, a governance and hygiene layer, and the scripts or runtime
machinery around an app. The workflow rules (infer before asking, one file per topic unless a
split is justified, approve each overwrite, review the proposal before touching anything) are
standing preferences, not book material.

## Where to start

Run a gate first: `grill-me-till-prd` for an idea, `risky-changes` for a risky
change, `build-review-ship` before anything ships. Before any of them, on a repo
that has no agent layer yet, `scaffold-repo` once so there is somewhere for the
spec, the decisions and the review to land. While you build, the toolkits are
the reference. When you review, open the matching review set — design first, then the
API set against the calls the service actually makes, then the code set against the
source when you have it.
