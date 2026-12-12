---
name: memory-corruption-review
description: Review C and C++ for memory corruption and judge what each bug actually buys an attacker — stack, heap and global overflows, off-by-one errors, the six exploitability questions, and what stack cookies, heap hardening, NX, ASLR, SafeSEH and pointer obfuscation do and do not stop. Use for "is this buffer overflow exploitable", "review this C code for memory safety", "what does this overflow give an attacker", or deciding the severity of a reported memory bug.
---

# Memory Corruption Review

Memory corruption is not a bug class so much as a capability: a write that lands outside
the object it was meant for. Whether that capability becomes code execution depends on
where the buffer lives, what sits next to it, how many bytes the attacker controls and
what the platform does about it. Review for the write first, then price it.

## 1. Find the write that can leave its object

- **Unbounded copies** into fixed buffers — the classic, and still the most common.
- **Off-by-one errors.** Array indexes run from `0` to `sizeof(array) - 1`, so a loop
  guarded by `i <= sizeof(dest)` writes one element past the end. The same mistake
  appears wherever a C string's terminating NUL is not counted: every string needs one
  byte more than its length.
- **Size checks against the wrong thing** — the source length instead of the destination,
  bytes where the API counts wide characters, a constant where the buffer was resized.
- **Stack overflows.** The target buffer sits in a stack frame, next to saved machine
  state and the return address. Historically the most straightforward to exploit.
- **Heap overflows.** The target sits in a heap chunk, usually preceded by a header
  holding the current block size, the previous block size, and in-use flags; free blocks
  are chained through list pointers stored in the block itself. Corrupting a header or a
  free-block pointer turns the allocator's own bookkeeping into a write primitive. BSD
  systems keep most of this state out of band, which changes the shape of the attack.
- **Global and static data overflows.** These segments hold no return addresses or chunk
  headers, so exploitation is application-specific: it depends on which variables sit
  next to the buffer and how they are used. Corruptible pointers raise the odds sharply.

## 2. Know the layout before you price the bug

Three regions matter: the stack (activation records holding locals, saved state and
parameters), the heap (chunks with inline headers and free lists), and persistent data
(global and static). Operating systems segment these further — initialised versus
uninitialised data, thread-local storage, per-library data sections — and shared
libraries map their own data after their code. When exploitability turns on what
neighbours a buffer, check the actual layout rather than assuming; the compiler may also
reorder locals, so the binary can disagree with the source.

## 3. Price it with six questions

A proof-of-concept exploit is the only certain answer and is usually too expensive for an
assessment. These six give a defensible estimate.

1. **Where is the buffer?** Stack, heap or persistent data decides what the attacker can
   reach and which technique applies.
2. **What else gets overwritten?** An overflow rarely stops at the intended target. On
   the stack it usually crosses local variables before it reaches the saved program
   counter — and a local pointer that is later freed must still be a valid address, which
   complicates the attack without preventing it.
3. **How many bytes can be overwritten, and how much control does the attacker have over
   the size?** Too few or too many both make exploitation harder; a caller-controlled
   length is the best case for the attacker.
4. **What data can be used to corrupt memory?** Sometimes the attacker does not control
   the bytes — a restricted character set, a single-byte overwrite, an attacker-sized
   `memset`. Then look at what the overwritten region holds: pointers to attacker data
   can make the attack easier, not harder.
5. **Are memory blocks shared?** A manager that hands the same block to two owners, or a
   block passed to two threads that assume exclusive access, is a corruption source whose
   exploitability is application-specific and timing-dependent — and still not low
   priority.
6. **What protections are in place?** See below.

## 4. Account for protections — and their limits

| Protection | What it stops | What it does not stop |
| --- | --- | --- |
| Stack cookies (canaries) | The straightforward stack smash past the saved return address | Anything that does not cross the cookie — an overwrite that stays inside the frame, or one aimed at a local pointer |
| Heap hardening | Unlink operations on corrupted headers: chunk cookies, and checks that next and previous pointers point back at the block being unlinked | Published bypasses exist; allocator-specific weaknesses remain |
| Non-executable stack and heap | Running attacker data directly | Returning into existing code in the executable or a shared library, or calling an API that marks a region executable |
| ASLR | Relying on static addresses | Anything mapped at a fixed address — an unrelocated base image, process-wide structures, the loader, non-relocatable libraries — and brute force where the randomisation is small |
| SafeSEH | Using an overwritten exception handler to bypass stack cookies | Modules with no registered exception table, handlers outside any module, or a legitimate handler that can be abused indirectly |
| Pointer obfuscation | Overwriting a long-lived function pointer to seize control | The corruption itself; denial of service remains, and pointers that are not encoded remain targets |

Mitigations change the likelihood, not the finding. Do not discount a memory corruption
bug because a protection is present — an unsafe module loaded into the process, or a
function parameter overwritten before the cookie is reached, can defeat it.

## 5. Report the severity honestly

Treat every memory corruption issue as potentially serious until you can show otherwise.
Vendors and developers routinely argue that a bug is not exploitable; history is full of
bugs that were not exploitable until someone found the path. At the same time, do not
inflate: state which of the six questions you answered, what you could not determine, and
what would settle it.

## Output

For each finding: the location and the write that leaves its object, the region it
corrupts, what sits in the overflow path, the attacker's control over length and content,
the protections in force and their limits for this specific bug, the impact you can
defend, and the fix — bound the copy, count the terminator, or size the check against the
destination.

## Related skills

- `program-structure-review` — the allocation-check-copy log that finds the miscalculated
  length in the first place.
- `c-language-vulnerability-review` — the conversion and arithmetic rules that produce
  most wrong lengths.
- `concurrency-state-review` — blocks shared between threads, which this skill treats as
  a corruption source.
