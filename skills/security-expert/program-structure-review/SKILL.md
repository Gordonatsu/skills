---
name: program-structure-review
description: Audit the building blocks a program is made of — variable relationships and initialisation, type confusion, lists and tables, loops and control transfer, function return values and side effects, and memory management with allocation-check-copy logs, allocator scorecards and error domains. Use for "does this function handle its error paths", "review this module for logic bugs", "are these return values checked", "is this allocation and copy safe", or a function-by-function audit of unfamiliar code.
---

# Program Structure Review

Most implementation flaws live in the small structures every program is built from: a
variable that should move in lockstep with another and does not, a loop whose
terminating condition forgets the destination size, a return value nobody reads, a
buffer whose allocation size and copy size were calculated by different people. This
skill audits those blocks one at a time, with a written log so coverage can be shown.

## 1. Audit variable use

- **Variable relationships.** Find variables whose values depend on each other or that
  together represent state — a buffer pointer and its remaining-space counter, a length
  and an offset. Decide the intended relationship, then look for a block that updates one
  without the other. The more variables encode one piece of state, the more ways there
  are to desynchronise them, and desynchronised state is what an attacker steers.
- **Structure and object mismanagement.** Check that every field is set on every path
  that can reach a use of it, and that partial updates leave the object in a state the
  rest of the code tolerates.
- **Initialisation.** Two failures: the declaration forgot an initialiser, or one code
  path reaches a use without ever assigning. An uninitialised read takes whatever the
  stack or heap holds, which an attacker may be able to influence, and it selects code
  paths nobody tested. Walk each path to the use, not just the happy path.
- **Arithmetic boundaries.** Three steps: find the operations whose boundary behaviour
  would have security consequences (length calculations and comparisons first); derive
  the problem domain — the set of operand values that wraps (for `length + 32 > sizeof(buffer)`
  with a 32-bit unsigned length, that is `0xFFFFFFE0` to `0xFFFFFFFF`; for a two-variable
  sum, any pair whose total exceeds the type); then decide whether that code path is
  reachable with values in that domain. Record the location and revisit it once you know
  each variable's constraints.
- **Type confusion.** Unions hold several types at one address on the assumption that
  only one is live. Look for the tag that says which, and for every place that reads or
  writes the union without checking it — especially where an integer can be treated as a
  pointer. A constructor that switches on a caller-supplied type and leaves a field unset
  for any other value produces exactly this.
- **Lists and tables.** For linked lists and hash tables, ask: does the algorithm handle
  the empty list; what happens with duplicate elements; are previous and next pointers
  updated on every path; are data ranges accounted for? A head or tail pointer that is
  not updated leaves stale elements reachable as though they were still in the list.

## 2. Audit control flow

- **Loops over attacker data.** The terminating conditions must account for the
  destination buffer, not just the source. Check for a missing size check, an incorrect
  one, a posttest loop that should be pretest, a missing or misplaced `break` or
  `continue`, and punctuation that changes what the loop body covers. A loop that writes
  is the dangerous case.
- **Flow transfer.** `break` is overloaded — it leaves a `switch` and it leaves a loop —
  so a `break` written to escape an `if` nested in a `switch` escapes the switch instead.
  `continue` inside a `switch` restarts the switch comparison. `goto` and `longjmp` move
  control across boundaries the author may not have considered. These survive review
  because they read plausibly.
- **Switch statements.** A missing `break` at the end of a case lets execution fall into
  the next one. Check every case body, including the ones added later.

## 3. Audit functions

Four patterns cover most function-call flaws: the return value is misinterpreted or
ignored; arguments are supplied in the wrong form; arguments are updated unexpectedly;
the call changes global state nobody expected.

**Keep a function audit log**, one entry per function:

- prototype;
- what it does, in one line;
- where it is defined, and every place that calls it;
- return type, and what each return value means;
- the conditions that produce an error return;
- return values that misrepresent the result — including a failure that returns success.

**Return values.** For every call, decide whether the return value is tested and whether
the test matches the documented meaning. An unchecked `malloc` followed by a `memcpy` is
the canonical case; a return value that means "bytes read" tested as a boolean, or an
error code compared against the wrong constant, is the subtle one. Ask what the program
does next when the error is undetected.

**Side effects.** A function that changes state beyond its return value is referentially
opaque. Two side effects matter most: pass-by-reference arguments the caller does not
expect to change — the classic is a `realloc` wrapper that moves the buffer while the
caller keeps the old pointer — and global state altered behind the caller's back.

**Argument meaning.** List the type and intended meaning of each argument, then check
every caller for a conversion or a wrong unit. Sign changes and sign extension change the
bit pattern the callee sees. Unit confusion is the common one: a length argument that
counts wide characters where the caller passed bytes, or vice versa. The harder a
function is to understand, the more likely it is to be called wrongly — so log what each
argument means and how the function uses it.

## 4. Audit memory management

**Allocation-check-copy (ACC) logs.** Almost every memory-management bug is a length
miscalculation, and an ACC log makes them visible. One row per allocation, four columns:

1. the formula for the allocated size (or the static size);
2. every length check applied to data before it is copied in;
3. every copy into the buffer, in order, with how it copies;
4. the discrepancies you spot between the three columns.

When the allocation formula and the copy formula were derived separately, the log shows
it immediately.

**Allocator scorecards.** Identify allocation routines early and score each one: is zero
legal; what does it round to; what is the maximum; what extra operations does it perform;
what are the exceptional circumstances; what errors can it return. The scorecard is the
shorthand you reuse at every call site.

**Error domains.** For a simple allocator, reduce the scorecard to the sets of input
values that produce memory corruption, each with its implication — for example, a range
that wraps and allocates a small chunk. At each call site you then only check whether a
value in a listed domain can arrive. Error domains work for any small, well-understood
function; for complex ones the summary loses too much and you need the full log.

**Double frees.** Track each pointer along every path of its life and check whether it is
freed twice. A second free hits either reused data or a free-list entry that gets handed
out twice, and both can be turned into code execution. Allocators on some platforms
detect it; do not assume yours does.

## Output

For each finding: the construct and its location, the state that goes wrong, the input or
sequence that reaches it, what an attacker gains, and the fix. Include the audit logs you
built — they are the evidence of coverage — and state which functions and paths you did
not examine.

## Related skills

- `c-language-vulnerability-review` — the conversion and arithmetic rules behind the
  boundary and argument checks here.
- `memory-corruption-review` — what an overflow or double free actually buys the attacker.
- `code-audit-process` — how to choose and sequence this review within a whole-codebase audit.
