---
name: unix-process-ipc-review
description: Review UNIX and Linux code that creates processes or crosses process boundaries — fork and shared open files, direct versus shell-mediated program invocation, what survives execve, resource limits, inherited file descriptors, environment arrays, pipes, System V IPC and UNIX domain sockets, and RPC decoding and authentication. Use for "review this process-spawning code", "inherited file descriptors", "environment variable injection", "IPC permissions", or auditing an RPC service.
---

# UNIX Process and IPC Review

A process boundary is a security boundary only if the code treats it as one. Most of the
flaws here are inherited state: a descriptor, an environment variable or a privilege that
crosses into a new program and is used there in a context the author did not consider.
Review what the program passes on, and what it hands to code it does not control.

## 1. Audit process creation and file sharing

A child is a near-copy of its parent, and descriptors are duplicated rather than
reopened — so parent and child refer to the same open file object in the kernel and share
its offset and flags. Two consequences:

- **Access is decided at open time.** A descriptor keeps the access it was opened with
  even if the file is renamed, its permissions changed, its owner changed, or it is
  deleted. Code that opens first and tightens later has already lost.
- **Duplicated descriptors share state.** `dup`, `dup2` and `fcntl` produce the same
  sharing as `fork`, including the file position — two processes writing through shared
  descriptors can interleave in ways independent opens would not.

## 2. Audit program invocation

- **Direct invocation** — `execve` with an argument array, no shell in the path.
- **Indirect invocation** — `popen`, `system`, backticks, Perl's two-argument `open`,
  `Runtime.exec` and their equivalents hand the string to a command shell. A shell is a
  general-purpose interpreter, so every metacharacter class becomes an attack: command
  separators chain extra commands, redirection operators read or write files, evaluation
  operators run arbitrary code, and variable definitions can change how the shell parses
  the rest of the line — redefining `IFS` is the classic.

The rule is simple: if any part of the command line comes from untrusted input, the
argument-array form is the one that cannot be reinterpreted.

## 3. Audit what survives execve

A new program keeps more than the author usually assumes: open file descriptors; the
signal mask (though installed handlers are lost); the effective user and group IDs, which
change to the file's owner or group if the program is setuid or setgid; the saved set-user
and set-group IDs, set from the effective IDs after that processing; the real user and
group IDs; and the process, parent and process group IDs. For each one, ask what the new
program does with it.

## 4. Audit process attributes

- **Resource limits.** Each resource has a soft limit the process may raise or lower
  freely, and a hard limit it can only lower — irreversibly, unless it is privileged.
  Check which limits the code sets and what the default leaves open: core file size
  (information disclosure on crash), CPU time, data segment size, maximum file size,
  locked memory, and the number of open files.
- **File descriptors.** Track which descriptors are open at the moment of a fork or exec,
  and whether the child closes the ones it should not keep — a socket or a privileged file
  handle inherited by an untrusted child is a capability handed across the boundary.
- **Environment arrays.** The environment crosses `execve` intact, and the new program
  reads it as configuration. Anything an attacker can set is attacker-controlled
  configuration: variables that change how the shell splits words, how the dynamic loader
  resolves libraries, or how a program locates its files.

## 5. Audit IPC

- **Pipes and named pipes** — check who can open the named end and what the reader assumes
  about the writer.
- **System V IPC** — message queues, semaphores and shared memory live in their own
  kernel namespace with their own nine-bit permission model (owner, group, others), and
  message queue permissions are checked on every operation rather than at open. Check the
  mode on each object, and for shared memory check who can attach.
- **UNIX domain sockets** — the route by which descriptors reach unrelated processes.
  Treat a passed descriptor as a capability transfer and ask what the receiver can do with
  it.

## 6. Audit RPC

- **Decoding.** With a definition file, `rpcgen` generates the XDR stubs. Hand-written
  stubs add a layer where the constants and error handling are the author's: a maximum
  string length taken from the wrong constant, or a decode failure that is not propagated,
  turns into a length error downstream.
- **Authentication.** `AUTH_NONE` means anyone may call anything. `AUTH_UNIX`/`AUTH_SYS`
  carries a user ID, group list and hostname that the client chooses — it is trust-based
  and worth no more than no authentication, because a client can simply claim to be root
  on the server's own host. `AUTH_DES` proves identity with a key. If the server verifies
  credentials itself, read that code: the check is where an RPC service decides who may
  call what.

## Output

For each finding: the call and its location, what crosses the boundary (descriptor,
environment, privilege, message), who controls it, what the receiving program does with
it, what an attacker gains, and the fix — close the descriptor, scrub the environment,
use an argument array, set the limit, or replace the authentication method.

## Related skills

- `unix-privilege-file-review` — privilege dropping and the file-system races that sit
  beside these process boundaries.
- `string-metacharacter-review` — shell metacharacters and filter evasion in detail.
- `concurrency-state-review` — signals, which also survive or vanish across `execve`.
