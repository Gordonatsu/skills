---
name: concurrency-state-review
description: Review in-process concurrency — reentrancy and asynchronous-safe code, race conditions on shared state, lock ordering and deadlock, starvation, lock-matching paths that never release, signal handlers that run at any moment, and PThreads and Windows threading vulnerabilities. Use for "is this race exploitable", "review this threaded code", "is this signal handler safe", "can this deadlock", or auditing locking and shared state inside one process.
---

# Concurrency and State Review

Concurrency bugs are hard to find because they are hard to reproduce: the same input
gives a different answer depending on scheduling, and the failure looks random. The
review is therefore structural rather than experimental — you look for the places where
an operation that must be atomic is not, where a lock is taken in an order that can
deadlock, and where code can run at a moment its author never considered. This skill
covers concurrency inside one process; state that goes stale across services belongs to
`distributed-failure-review`.

## 1. Establish what has to be atomic

Any operation that reads or writes a shared resource and must not be interrupted
mid-way is an atomicity requirement. A writer that is halfway through updating a shared
block while a reader copies out of it leaves the resource inconsistent for both. List the
shared resources first — global variables, objects that are not local to the thread,
handles to global objects, queues between a producer and its consumers — because every
later question hangs off that list.

## 2. Check reentrancy and asynchronous safety

A function is **reentrant** when several instances can run concurrently in one address
space without producing inconsistent state. A function is **asynchronous-safe** when it
is also correct if interrupted by an asynchronous event such as a signal handler or an
interrupting thread. Async-safe implies reentrant, not the reverse — and not every thread
API is async-safe: using a PThreads mutex inside a signal handler can deadlock the
program.

Look for functions with static storage, functions that modify globals or shared resources
without locking, and library calls that are not safe to interrupt — the allocator and the
logging functions are the usual offenders.

## 3. Find the races

Three steps:

1. Identify the resources acted on by more than one thread.
2. Decide whether the chosen locking primitive fits: one writer at a time needs a mutex
   or critical section; many readers need something else; a bounded resource needs a
   semaphore.
3. Read the code that modifies the resource and check that the lock is actually taken —
   and that it is held across the whole operation, not just part of it.

The common shape is a producer appending to a shared queue while consumers pop from it
with no lock at all: a consumer interrupted between reading the head and advancing it
leaves the queue in a state neither thread expected.

## 4. Find starvation and deadlock

- **Deadlock** comes from acquiring several locks in different orders. Two threads that
  take the same two mutexes in opposite order will each hold what the other needs.
- **Starvation** comes from a thread that never gets the object it waits for — waiting on
  too many objects at once, or losing the scheduler to higher-priority threads.
- **Lock matching.** Count waits against releases on every path, not just the obvious
  one. A loop that `continue`s after `WaitForSingleObject` without calling `ReleaseMutex`
  leaves the mutex permanently owned: the same thread keeps re-acquiring it, and no other
  thread ever can. Then ask the harder question — can a signal interrupt a thread that
  holds a lock and re-enter the program somewhere else?

## 5. Audit signal handling separately

A handler runs at any point between its installation and its removal, so every action in
that window can be interrupted.

- The handler must be async-safe. Record which library functions it calls and which of
  them are not — a handler that calls `malloc`, `free` or `syslog` is already suspect.
- Check the handler's assumptions about global state. A cleanup handler that frees a
  global pointer the main flow has not yet set is a crash waiting for the right moment.
- Treat `longjmp` and `siglongjmp` in a handler as a finding until proven otherwise: the
  handler never returns, so it is not async-safe unless it jumps straight to an exit. When
  execution returns to the `setjmp` point, registers and the stack pointer are restored but
  stack variable values, globals and shared resources may have changed — and authors
  routinely assume the state they left behind.

Keep a **signal handler scoreboard** per handler: name, location, which signal, where it
is installed, where it is removed, which unsafe library functions it uses, and notes on
what it would mean to interrupt a specific caller at a specific point.

## 6. Audit threads

Threading flaws come from incorrect use of the synchronisation objects rather than from
the thread model itself: unsynchronised access to shared state produces races, and
improperly used locks produce deadlock and starvation. Audit them the same way as
interprocess synchronisation — build a scoreboard of the locking mechanisms in use and
note every dangerous situation against it.

## Output

For each finding: the shared resource or lock, the location, the interleaving that
produces the bad state (which thread does what, in what order), what an attacker gains —
a crash, a corrupted record, a bypassed check — whether the interleaving is reachable
from untrusted input, and the fix.

## Related skills

- `distributed-failure-review` — stale security state, mis-ordered updates and
  convergence across services and queues.
- `memory-corruption-review` — memory blocks handed to two owners at once.
- `program-structure-review` — the audit-log habit these scoreboards extend.
