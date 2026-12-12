---
name: windows-platform-security-review
description: Review Windows native code against the platform's own security model — named objects and namespaces, access tokens and impersonation, security descriptors, access masks and ACL inheritance, DLL and process loading, services, file and registry permissions, name squatting, named pipes and mailslots, window messaging and shatter attacks, RPC servers with context handles, and COM, DCOM and ActiveX. Use for "review this Windows service", "DLL hijacking", "named pipe squatting", "Windows ACL review", or auditing a COM or RPC server.
---

# Windows Platform Security Review

Windows security is object-based: everything securable is an object with a security
descriptor, and every access is checked against the token of the process or thread making
it. The audit therefore follows the objects — what the code creates, what names it gives
them, what permissions it sets, and who can reach them first. The platform details below
are the classic Win32 model; re-map any API to the current equivalent before you rely on a
specific flag.

## 1. Map the object surface

Objects are named or unnamed. Unnamed objects can only be shared by duplicating a handle
or inheriting one; named objects live in a hierarchical namespace that behaves like a file
system, with a global namespace and a per-session namespace. Anything named is visible to
every process that queries the namespace, and a name an attacker can create first is a
name the application will open — the squatting pattern that recurs through this skill.
Symbolic links in the object namespace are the exception: creating one requires
administrative privilege.

## 2. Audit tokens and impersonation

An access token describes a security context: the user SID, the group list, the logon
session SID, the privilege list, a default DACL applied when a NULL DACL is supplied, and
any restricting SIDs. A primary token is created at logon and copied for each process and
thread, so a process can adjust its own copy without affecting the session.

Impersonation lets a thread act with another session's credentials — either by assigning
a token with `SetThreadToken`, or, in the client/server IPC case, by having the server
duplicate the client's credentials so the server's work is authorised as the client. Every
impersonation is a privilege decision: check what the server does while impersonating, what
it does after reverting, and whether the impersonation level is the one the design needed.

## 3. Audit security descriptors and ACLs

A security descriptor carries an owner SID, a group SID, a DACL of access control entries,
and a SACL of audit entries. Read the DACL as a list of ACEs — what access is granted or
denied to which SID, on the object itself and on everything it inherits.

- **Access masks** split into standard rights that apply to any object — `DELETE`,
  `READ_CONTROL`, `WRITE_DAC`, `WRITE_OWNER`, `SYNCHRONIZE` — and object-specific rights
  whose meaning depends on the object type.
- **Inheritance** is where the escalation hides. A container's ACEs flow to children
  according to the inherit flags, and an inherited permission that makes a sensitive child
  writable to everyone lets an attacker place a file that is later loaded and executed.
- **Auditing an ACL** means resolving the effective permissions: the object's own ACEs plus
  everything inherited from above.

## 4. Audit process and library loading

The DLL search order is the classic vector: if the loader does not find the library in the
application directory, it has historically searched the current directory before the
system directories, so an attacker who can write to the directory a victim runs a command
from supplies a same-named library that runs in the victim's context. Later hardening
changed the order and added explicit search modes — check which protection the target
platform actually applies. Also review process loading through `ShellExecute`, and whether
a service is configured to interact with the desktop.

## 5. Audit files and the registry

Check file permissions on everything the installation creates, the file I/O API calls that
open with permissive creation modes, and link handling. In the registry, permissions on
keys matter, and so does squatting: a key created before the application creates it keeps
its own values, and `RegCreateKeyEx` reports through its disposition parameter whether it
created the key or opened an existing one — code that ignores that value cannot tell the
difference.

## 6. Audit IPC

- **Named pipes.** Check the pipe's security descriptor, the creation flags, and the
  squatting exposure on both sides. A server that uses a predictable name and does not
  claim the first instance can be impersonated by an attacker who creates the pipe first; a
  client that connects to a predictable name can be connected to an attacker's pipe. Pipe
  pools created with `ConnectNamedPipe` have their own timing exposure.
- **Impersonation in pipes** — what the server does with the client's identity, and when it
  reverts.
- **Mailslots** carry the same permissions and squatting questions.
- **Window messaging.** The messaging architecture has no way to verify a message's source,
  so a privileged process with a message pump on a user's window station can be driven by
  that user — the shatter attack. Filtering one message is not a fix; the root cause is a
  privileged process interacting with a hostile desktop. Check whether the service is
  interactive at all.

## 7. Audit RPC and COM

For an RPC server, review the transports and endpoints it exposes, the IDL and its
generated stubs, the application configuration files, the impersonation level used per
call, threading, and the state mechanism. **Context handles** are the state mechanism — the
runtime translates a client token back to a server pointer — and they are not an
authentication mechanism: a handle sniffed or leaked by another interface becomes a
capability.

For COM and DCOM, review the application identity it runs under, the subsystem access
permissions and launch permissions, the access controls on each interface, impersonation
settings, and, for ActiveX controls, what the control can do when a page instantiates it and
which zones can do so.

## Output

For each finding: the object or interface and where it is created, the name it is given and
who can squat it, the effective permissions (own plus inherited), the token or impersonation
level in force at the moment of the check, what an attacker reaches, and the fix — a
tighter DACL, a non-predictable name claimed at creation, a non-interactive service, or an
explicit impersonation level.

## References

- `references/windows-audit-surface.md` — the per-area checklists: token fields, ACE and
  inheritance flags, access-mask categories, the DLL search order and its hardening, pipe
  and mailslot creation flags, RPC context-handle rules, and the DCOM permission model.

## Related skills

- `operational-security-review` — host hardening and the deployment around the application.
- `access-control-review` — the design-level authorization model these mechanisms implement.
- `concurrency-state-review` — threading inside the service.
