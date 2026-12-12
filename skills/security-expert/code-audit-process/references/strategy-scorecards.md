# Auditing strategy scorecards

Every strategy in the three families is scored on the same nine fields, so they can be
compared before you commit a cycle to one of them.

| Field | What it tells you |
| --- | --- |
| Start point | Where tracing begins |
| End point | Where tracing stops |
| Tracing method | Flow sensitivity and direction (see the matrix below) |
| Goal | What kind of flaw the strategy targets |
| Difficulty | Easy / moderate / hard / very hard — falls as you learn the code |
| Speed | Very slow / slow / medium / fast / very fast |
| Comprehension impact | Very low / low / medium / high / very high — how much the strategy teaches you about the system |
| Abstraction | The layer the strategy works at, from basic implementation up to architecture |
| Strengths / Weaknesses | What it buys and what it costs |

## Flow sensitivity and direction

A trace is described by two independent choices.

| | Not data-flow sensitive | Data-flow sensitive |
| --- | --- | --- |
| **Not control-flow sensitive** | Read the function in isolation | Follow the variables you care about; skip calls that do not touch them |
| **Control-flow sensitive** | Read every function it calls | Follow what the program would actually do with a known value |

Direction is separate: **forward** from entry points, trust boundaries or the top of a
key algorithm; **backward** from a candidate point towards the entry points.

Source: `Code Navigation — Ch4 §External Flow Sensitivity, §Tracing Direction`

## Code comprehension strategies

Read the source directly to find flaws and build understanding. Highest comprehension
impact, slowest, and the only family that reliably finds subtle flaws.

### CC1 — Trace malicious input

Start: data entry points. End: security vulnerabilities, open-ended. Tracing: forward,
control-flow and data-flow sensitive. Goal: discover security problems caused by
malicious input, guided by the threat model or by known vulnerability classes.
Difficulty: hard. Speed: very slow. Comprehension impact: high. Abstraction: basic
implementation through implementation logic.

Strengths: inherent focus on security-relevant code; can find subtle or abstract flaws;
hard to go off track. Weaknesses: code and data paths balloon in object-oriented code;
easy to overlook issues when tired; requires focus and experience. If the first input you
trace opens five or six files before anything happens, stop and review modules or
classes first.

Source: `Code-Auditing Strategies — Ch4 §Trace Malicious Input (Table 4-4)`

### CC2 — Analyze a module

Start: the first line of a source file. End: the last line of that file. Tracing:
forward, neither control-flow nor data-flow sensitive. Goal: read each function in a
vacuum and document potential issues. Difficulty: very hard. Speed: slow. Comprehension
impact: very high. Abstraction: basic implementation through design.

Strengths: you learn the language of the application; cohesive modules are easier to
analyse; finds subtle and abstract flaws. Weaknesses: mentally taxing; constant
documentation demands discipline; easy to mismanage time.

Source: `Code-Auditing Strategies — Ch4 §Analyze a Module (Table 4-5)`

### CC3 — Analyze an algorithm

Start: the start of a key algorithm. End: the end of that algorithm. Tracing: forward,
neither control-flow nor data-flow sensitive. Goal: examine the algorithm for weakness
in design or implementation. Difficulty: very hard. Speed: slow. Comprehension impact:
very high. Abstraction: basic implementation through design.

Strengths: you cannot go off track; finds subtle and abstract flaws. Weaknesses: mentally
taxing; lacks context. Effectiveness depends entirely on the algorithm you pick — choose
pervasive, security-critical ones: the code that enforces the security model, implements
cryptography, or sits in most input paths.

Source: `Code-Auditing Strategies — Ch4 §Analyze an Algorithm (Table 4-6)`

### CC4 — Analyze a class or object

Start: an object. End: every reference to that object examined. Tracing: forward, neither
control-flow nor data-flow sensitive. Goal: study the interface and implementation of an
important object to find vulnerabilities in how the system uses it. Difficulty: hard.
Speed: slow. Comprehension impact: very high. Abstraction: basic implementation through
design.

Strengths: less likely to go off track than module analysis; finds subtle and abstract
flaws. Weaknesses: mentally taxing; may lack context; more likely to go off track than
algorithm analysis. Better than CC2 for object-oriented code, because objects tend to be
cohesive.

Source: `Code-Auditing Strategies — Ch4 §Analyze a Class or Object (Table 4-7)`

### CC5 — Trace black box hits

Start: data entry points. End: security vulnerabilities, open-ended. Tracing: forward,
control-flow and data-flow sensitive. Goal: trace an input path that black-box or fuzz
testing already flagged. Difficulty: moderate. Speed: fast. Comprehension impact:
medium. Abstraction: basic implementation through design.

Strengths: traces a known issue; easy to stay on track; the least mentally taxing
comprehension strategy. Weaknesses: ignores every path the testing approach cannot
reach; false positives can burn the cycle. Use existing QA harnesses, but push input past
the parameters they already check.

Source: `Code-Auditing Strategies — Ch4 §Trace Black Box Hits (Table 4-8)`

## Candidate point strategies

Two steps: build a list of suspect sites, then examine the source to decide whether each
one matters. Fast and low-comprehension, and only as good as the list.

### CP1 — General candidate point approach

Start: potential vulnerabilities. End: any form of user-malleable input. Tracing:
backward, control-flow and data-flow sensitive. Goal: given a list of potential
vulnerabilities, decide whether they are exploitable. Difficulty: easy to moderate.
Speed: medium. Comprehension impact: low. Abstraction: basic implementation through
complex implementation.

Strengths: good coverage of known vulnerability classes; not mentally taxing; hard to go
off track. Weaknesses: biases you towards confirming a limited set of issues;
comprehension stays low; results are only as good as the candidate points. A tool report
such as "`sprintf()` used on a stack buffer" is a candidate, not a finding — you still
have to show that an attacker controls an argument and can make it long enough.

Source: `Code-Auditing Strategies — Ch4 §General Candidate Point Approach (Table 4-9)`

### CP2 — Automated source analysis tool

Same start, end and tracing as CP1; the candidate list comes from an analysis tool.
Difficulty: easy to moderate. Speed: fast to very slow, depending on the false-positive
rate. Comprehension impact: very low. Abstraction: basic implementation through complex
implementation.

Source: `Code-Auditing Strategies — Ch4 §Automated Source Analysis Tool (Table 4-10)`

### CP3 — Simple lexical candidate points

Candidates come from pattern matching across the codebase — format strings and SQL
injection are the obvious cases. Difficulty: easy to moderate. Speed: fast to medium,
depending on how many points the search returns. Comprehension impact: low. Abstraction:
basic implementation through complex implementation.

Strengths: good coverage of known classes; not mentally taxing; hard to go off track.
Weaknesses: confirms only a limited set of issues; comprehension impact is almost
non-existent; the results are only as good as the search pattern. Pair the list down
first by discarding points in modules that never touch untrusted input, then run CP1 on
what is left.

Source: `Code-Auditing Strategies — Ch4 §Simple Lexical Candidate Points (Table 4-11)`

### CP4 — Simple binary candidate points

The same shape as CP3, run against the binary — for example listing `MOVSX` instructions
to find sign-extension candidates. Essential when source is unavailable. Difficulty,
speed, comprehension impact and abstraction match CP3.

Source: `Code-Auditing Strategies — Ch4 §Simple Binary Candidate Points (Table 4-12)`

### CP5 — Black box-generated candidate points

Work backward from a fault that black-box testing produced. Difficulty: easy to
moderate. Speed: fast to medium. Comprehension impact: low. Abstraction: basic
implementation through complex implementation.

Strengths: good coverage of known classes; not mentally taxing; hard to go off track.
Weaknesses: confirms only a limited set of issues; comprehension impact is almost
non-existent; the results are only as good as the tool.

Source: `Code-Auditing Strategies — Ch4 §Black Box-Generated Candidate Points (Table 4-13)`

### CP6 — Application-specific candidate points

After time in a codebase you start noticing recurring vulnerable patterns and idioms — a
database wrapper, a string-handling routine. Turn them into a small scripted search and
generate candidates from that. Difficulty: easy to moderate. Speed: fast. Comprehension
impact: very low. Abstraction: basic implementation through implementation logic.

Strengths: the best balance of speed and depth of coverage; not mentally taxing; hard to
go off track. Weaknesses: needs a thorough understanding of the codebase first;
comprehension impact is almost non-existent; biases you towards confirming a limited set
of issues.

Source: `Code-Auditing Strategies — Ch4 §Application-Specific Candidate Points (Table 4-14)`

## Design generalization strategies

Infer higher-level design abstractions from the implementation, then look for logic and
architectural flaws. Slowest and most demanding; the only route to design bugs in code
with no design document.

### DG1 — Model the system

Start: the beginning of the module under review. End: security vulnerabilities,
open-ended. Tracing: varies. Goal: find more abstract logic and higher-level
vulnerabilities by modelling the system's actual behaviour. Difficulty: hard. Speed:
slow. Comprehension impact: very high. Abstraction: implementation logic through
architectural.

Strengths: the most effective method for logic and design vulnerabilities; can surface
some operational vulnerabilities; leaves you with detailed knowledge of the design and
architecture. Weaknesses: needs a strong understanding of the implementation; easy to go
off track; requires focus and experience; time consuming. Model only the security-critical
components — the security subsystem, the input-handling chain, the frameworks used
throughout the application.

Source: `Code-Auditing Strategies — Ch4 §Model the System (Table 4-15)`

### DG2 — Hypothesis testing

Start: the beginning of the code elements under review. End: security vulnerabilities,
open-ended. Tracing: varies. Goal: find more abstract vulnerabilities by modelling actual
behaviour. Difficulty: hard. Speed: medium. Comprehension impact: very high. Abstraction:
implementation logic through architectural.

Strengths: faster than DG1 for design issues in individual elements; builds a good
understanding of design aspects; well suited to complex and subtle issues. Weaknesses:
easy to go off track; a poor assumption derails the elements reviewed after it; mentally
taxing. Necessary for medium and large applications, which are too big to hold in your
head at once.

Source: `Code-Auditing Strategies — Ch4 §Hypothesis Testing (Table 4-16)`

### DG3 — Deriving purpose and function

Start: the beginning of the code elements under review. End: security vulnerabilities,
open-ended. Tracing: varies. Goal: find more abstract vulnerabilities by modelling actual
behaviour. Difficulty: hard. Speed: medium. Comprehension impact: very high. Abstraction:
implementation logic through architectural.

Strengths: focuses on areas already known to be security relevant; builds a more complete
model of the design and architecture; deepens understanding of individual design aspects.
Weaknesses: poor assumptions derail later elements; mentally taxing. A practical route:
pick elements that appear to enforce a trust boundary, then derive the trust levels,
privileges and structure from the implementation.

Source: `Code-Auditing Strategies — Ch4 §Deriving Purpose and Function (Table 4-17)`

### DG4 — Design conformity check

Start: the beginning of the module under review. End: the end of that module. Tracing:
forward, control-flow and data-flow sensitive. Goal: find vulnerabilities caused by
deviations from the specification. Difficulty: moderate. Speed: medium. Comprehension
impact: medium. Abstraction: implementation logic through design.

Strengths: hard to go off track; a good balance of implementation and design
understanding; far easier than deriving function with no design at all. Weaknesses:
misreading the design hides vulnerabilities; the strategy is only as good as the design's
quality and accuracy. Concentrate on the gray areas of commonly travelled paths — cases
where the correct action is undefined and the implementation decides.

Source: `Code-Auditing Strategies — Ch4 §Design Conformity Check (Table 4-18)`
