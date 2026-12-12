---
name: code-audit-process
description: Run a source-code security review as a structured process — scoping and access, iterative plan/work/reflect cycles, code navigation and tracing direction, and the comprehension, candidate-point and design-generalization strategy families. Use for "audit this repo for security bugs", "where do I start reading this codebase", a pre-release code review, or choosing between a top-down and bottom-up review.
---

# Code Audit Process

A code review is not a checklist swept across a repository. The moment you know least
about an application is the moment you start, so a process that front-loads a design
review and then executes it will miss what only becomes visible once you know the code.
Run the review as a cycle instead: scope it, pick a strategy for the next stretch of
work, work it with notes, then reflect and re-plan.

## 1. Scope before you read

Answer four questions before opening a file.

- **What is the goal?** "Find the worst bug fast", "cover as much as the budget allows"
  and "be as thorough as possible" are different jobs with different endings. A business
  sometimes wants the obvious issues found rather than the subtle ones; that is a
  legitimate goal, and chasing only the interesting bug does not serve it.
- **What access do you have?** Source only, binary only, both source and a working
  build, a checked build carrying debug information, or strict black box. Each caps the
  thoroughness you can reach and changes the technique mix. Source plus a working build
  is the most time-effective; the others cost more time for the same depth.
- **How much time?** Reviewers pace at roughly 100 to 1,000 lines an hour depending on
  experience, language and code quality — sample the code before estimating. Review does
  not scale linearly: the first stretch teaches you the idioms and the developer habits,
  so later code goes faster.
- **What information exists?** Developer interviews, developer documentation, standards
  documentation, source profiling, system profiling.

## 2. Choose the shape of the review

- **Top-down** — start from the threat model and walk the security-relevant paths it
  names. Finds design flaws first, then logic, then low-level bugs. Fails when the
  documentation does not match the implementation, which is common.
- **Bottom-up** — start from the implementation and build the design model as you go.
  Nothing goes unreviewed, but time goes into code that turns out not to be security
  relevant, and you only learn that afterwards.
- **Hybrid** — alternate per component. When the design is missing or stale this is the
  default. Begin by establishing, even roughly: application purpose, assets and entry
  points, components and modules, intermodule relationships, fundamental security
  expectations, and major trust boundaries. Refine as you go.

Skip the design review when there is no documentation, the documentation is stale, a
third party withholds it, the developers are unavailable or hostile, or nobody will pay
for it. Say that you skipped it and why.

## 3. Work in plan → work → reflect cycles

Switch techniques every few hours. Concentration is finite, different flaws show from
different angles, and variety keeps discipline.

**Plan.** Pick the next strategy and a target you can finish in two to eight hours —
"enumerate every entry point", "list every unbounded string call", "trace this one
suspicious path", "check this component against its design". Keep a master ideas list:
every exploitation idea that occurs to you while reading, captured immediately and
tested when time allows.

**Work.** Take notes thorough enough that a peer could reproduce your coverage and
justify each finding. Do not chase a fascinating bug past the point where the rest of
the application goes unreviewed — record it and come back if time allows, and if it
does not, say so in the report. When focus drops, switch to a less taxing technique
rather than stopping.

**Reflect.** Ask what you learned, whether you are on the security-relevant components,
whether you went down a rabbit hole, whether the ideas list is growing, whether your
notes are sufficient, and whether your model still matches the implementation. Re-plan
if the approach is not working — but do not abandon it merely because you found
nothing; the code may be sound or the bugs subtle. Have someone else read the parts
that are complex or where you are unsure.

## 4. Navigate deliberately

Two choices govern every trace.

**Flow sensitivity** — how far you follow out of the function you are reading:

- neither control nor data flow: read the function in isolation;
- control flow only: read every function it calls;
- data flow only: follow the variables you care about and skip calls that do not touch them;
- both: follow what the program would actually do with a known value.

Experienced reviewers work mostly *insensitive* — functions in isolation — and trace
only when they must, because every hop costs a mental context switch.

**Tracing direction** — forward from entry points, trust boundaries or the top of a key
algorithm to evaluate what the code does; backward from a candidate point to evaluate
whether it is reachable. Backward tracing covers fewer paths, but it is only as good as
the candidate list, and it misses logic flaws that no pattern matches.

## 5. Pick a strategy for the cycle

Three families; the scorecards are in `references/strategy-scorecards.md`.

- **Code comprehension (CC1–CC5)** — read the code to find flaws and learn the system.
  Highest comprehension impact, slowest, finds the subtle bugs.
- **Candidate point (CP1–CP6)** — build a list of suspect sites (a pattern search, a
  static analyser, a binary pattern, a black-box hit, or idioms you noticed), then
  back-trace each to an entry point. Fast, low comprehension, only as good as the list.
- **Design generalization (DG1–DG4)** — infer the design from the implementation and
  look for logic and architectural flaws. Slowest and most demanding, and the only way
  to find design bugs in code that has no design document.

Start a hybrid review with the easy strategies while you build understanding, move to
harder ones as the model forms, and finish with design-level strategies.

## 6. Apply the tactics

- **Internal flow analysis.** Inside a function, follow both control and data flow. Read
  the error paths: they are rarely executed, rarely tested, rarely audited. Watch for
  pathological functions with many small non-terminating branches — walk each path
  separately, including paths that make no logical sense but are not prohibited by the
  implementation.
- **Subsystem and dependency analysis.** Identify early which subsystems the code leans
  on — custom allocators, string and buffer handlers, parsers, replacements for file
  and network APIs, storage classes — and learn how each differs from the system
  original. When you meet a system function you do not know, learn exactly what it does.
- **Rereading.** Make at least two passes, each aimed at a different class: one for
  arithmetic and memory, one for return values and error-prone APIs, one for
  synchronisation. Skip passes that cannot apply — no threads, no shared state, no
  asynchronous events.
- **Desk-checking.** When a fragment is too tangled to hold in your head, build a table
  of its variables, seed them with values the code may not handle, and step line by
  line updating them.
- **Test cases.** Derive boundary values from the code itself: zero, one, negative,
  maximum, maximum minus the constant the code adds, and values that make an overflow
  check pass and then overflow later in the same path.

## 7. Document, then support the fix

Each finding carries: location (file, function, line or range), vulnerability class,
description, prerequisites, business impact, proposed remediation, and risk with
severity and probability kept separate. Close with an overall summary of how the
application measured up, written without condescension.

Review the proposed fixes — remediation review routinely finds that a fix is incomplete
or introduces a new flaw. When a serious issue cannot be fixed in time, help identify
operational stopgaps instead of leaving the finding open.

## Output

The scope you set and what you skipped, the strategies and passes you actually ran, the
findings in the format above ordered by risk, what you examined and found sound, and
what you could not assess.

## References

- `references/strategy-scorecards.md` — the fourteen strategies with start point, end
  point, tracing method, goal, difficulty, speed, comprehension impact, strengths and
  weaknesses, plus the flow-sensitivity matrix.
