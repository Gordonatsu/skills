---
name: unix-privilege-file-review
description: Review UNIX and Linux code that touches privileges or the file system — setuid and setgid programs, dropping privileges permanently or temporarily, file and directory permissions, directory safety and hostile locations, symbolic and hard links, TOCTOU and permission, ownership and directory races, temporary file creation and reuse, and the stdio file interface. Use for "is this temp file safe", "review this setuid program", "TOCTOU", "symlink attack", or auditing file handling in a daemon or installer.
---

# UNIX Privilege and File Review

On a multi-user UNIX machine the file system is a shared space that other users can
manipulate while your program runs. Code that is correct in a private directory becomes
exploitable the moment it writes to `/tmp`, takes a filename from a user, or runs with
elevated privileges. This skill audits privilege handling and file handling together,
because most of the attacks use one to abuse the other.

## 1. Audit privilege use

- **Reckless use.** A privileged program performing a dangerous action for an unprivileged
  user without first limiting itself is the plain case — a setuid program that opens a
  path the caller chose and hands back the contents.
- **Dropping permanently.** `setuid(getuid())` is the idiom, and it is incomplete for a
  program that is both setuid and setgid: the effective group ID stays privileged. Drop
  group privileges first, then user privileges, and account for supplemental groups.
- **Dropping temporarily.** A temporary drop can be undone: after memory corruption the
  attacker calls `seteuid(0)` and regains everything. Using `seteuid` where `setuid` was
  meant is the classic mistake. Permanent, as early as possible, is the safe design for a
  setuid program.
- **Order matters.** Relinquishing privileges in the wrong order leaves one of them in
  force; check the sequence, not just the presence of the calls.

## 2. Audit file and directory permissions

A directory's bits mean something different from a file's:

| Bit | On a directory |
| --- | --- |
| read | list the entries |
| write | create, delete and rename entries — regardless of the permissions or ownership of the files themselves |
| execute (search) | enter the directory and reach the files inside it; without it, everything below is closed |

The sticky bit makes a writable directory append-only for other people's files, which is
what makes `/tmp` usable. On some systems a setgid directory passes its group to files
created inside it. Check what the directory grants, not only what the file grants.

## 3. Audit directory safety

Where a file is created decides whether creating it safely is enough.

- **Writable by an unprivileged user** — the attacker can delete what you create, create a
  conflicting name before you do, or rename your file after the fact.
- **Writable and sticky** — post-creation tampering is blocked, but everything around
  creation is still dangerous.
- **Owned by the attacker** — they can change the directory's permissions and group at
  will, locking the process out or timing its actions.

Every directory in the path must be safe, not just the last one: an attacker with write
access to a parent can replace the secure subdirectory and its contents wholesale.

## 4. Audit paths and hostile locations

A hostile location is anywhere another user can interfere with, manipulate, interrupt or
hijack the use of a file. Treat these as hostile by default:

- any filename or directory built from user input;
- new files and directories a privileged process creates with lenient permissions;
- public directories — `/tmp`, `/var/tmp`, the mail spool.

Reading static files owned by privileged users in a protected location is the safe case.
Anything beyond that needs the checks below.

## 5. Audit links

- **Symbolic links** are small files whose contents are a path; the kernel follows them
  during path resolution, so a name you checked can resolve somewhere else by the time you
  open it.
- **Hard links** are several directory entries pointing at one inode. Permission and
  ownership changes through one name apply to all of them, and the inode lives until the
  link count reaches zero and every descriptor is closed.

## 6. Audit races

**TOCTOU** — time of check to time of use — is any gap between checking a resource and
using it. `access()` followed by `open()` on the same path is the canonical instance: the
attacker unlinks the file and replaces it with a symlink in between. Do not dismiss the
window as too small; attackers widen it by loading the system, flooding the network,
sending job-control signals to stop and restart a setuid program, or watching directory
events.

Three specific shapes:

- **Permission races.** Creating a file with permissive bits and tightening them
  afterwards is too late: a process that opened it in the window keeps a descriptor with
  the permissive access. `fopen` creates with mode 0666 minus the umask, so the window is
  open unless the umask closes it — set the permissions on creation, or use `fchmod` on a
  descriptor you already hold exclusively.
- **Ownership races.** Creating a file with dropped privileges and then `fchown`-ing it to
  a privileged owner leaves the same window: anyone who opens it before the `chown` keeps
  read and write access.
- **Directory races.** Descending into user-controllable directories lets the user move
  things around underneath the traversal. Watch for infinite symlink recursion when the
  program does its own path walking, and remember that `getcwd` reports the resolved path,
  not the symlinked one you arrived through.

## 7. Audit temporary files

**Unique creation.** `mktemp` fills a template from the process ID and a fixed pattern —
predictable — and then leaves a gap between the uniqueness check and the `open`, which is
where the symlink attack lands. Creation has to be atomic: create with `O_CREAT | O_EXCL`
so the call fails if the name exists.

**Reuse of an existing file.** Opening a temp file that may already exist is harder than
creating one:

- `lstat` then `open` introduces a race before the open;
- `open` then `fstat` follows symlinks unless the platform's `O_NOFOLLOW` is used — and
  even then only the last path component is covered;
- a link-count check after opening can be defeated by deleting the attacker's link after
  you opened it.

Decide which of these the code relies on, and state the residual exposure.

## Output

For each finding: the call and its location, the path or privilege involved, the attacker
action that exploits it and the window it needs, what the process then does with the wrong
file or privilege, and the fix — atomic creation, descriptor-relative operations, a safe
directory, or privileges dropped earlier and permanently.

## Related skills

- `unix-process-ipc-review` — process creation, inherited descriptors and environment,
  IPC and RPC.
- `operational-security-review` — host hardening and what the deployment exposes.
- `concurrency-state-review` — the in-process races that sit beside these file races.
