# Windows audit surface

The checklists below cover the platform areas a Windows security review walks. Entries
marked with a source line are taken from the reference text; the remaining entries name the
area to check and the question to ask, because the specific API surface has moved on since
that text was written — re-map each one to the current API before you rely on a flag name.

## Objects and namespaces

- Objects are named or unnamed. Unnamed objects are shared only by duplicating a handle or
  through handle inheritance.
- Named objects sit in a hierarchical namespace that works like a file system — directories,
  subdirectories, objects, and links. There is a global namespace and a per-session
  namespace.
- Any named object is visible to processes that query the namespace, whether or not they can
  open it. A name an attacker creates first is a name the application opens.
- SymbolicLink objects in the namespace can point anywhere, but creating one requires
  administrative privilege, so the file-system-style symlink attack does not carry over.

Source: `Objects and the File System — Ch11 §Object Namespaces`

## Access tokens

A token carries:

| Field | What it identifies |
| --- | --- |
| Security identifier | the user |
| Group list | every group the user belonged to at logon |
| Session security identifier | the logon session |
| Privilege list | the special rights needed for system tasks |
| Default DACL | applied when a creation routine is given a NULL DACL and inheritance requires one |
| Restricting SID list | the restricted SIDs, for restricted tokens |

A primary token is created at logon and **copied** for each process and thread, so one
process can adjust its own attributes without affecting the rest of the session.

Source: `Objects and the File System — Ch11 §Access Tokens`

## Impersonation

Two forms:

1. Generate a token and assign it to a thread with `SetThreadToken`, which requires
   `SE_TOKEN_IMPERSONATE` on the target thread handle.
2. In client/server IPC, the server duplicates the client's credentials so its work is
   authorised as the client — the mechanism behind single sign-on.

For every impersonation site, record: what runs while impersonating, what runs after
reverting, and whether the impersonation level matches what the design requires.

Source: `Objects and the File System — Ch11 §Impersonation`

## Security descriptors

Components: owner SID, group SID (largely unused in Win32), DACL (which SIDs get which
access), SACL (which accesses raise an audit event).

Auditing an ACL means resolving effective permissions — the object's own ACEs plus
everything inherited — and reading each ACE as "this access, granted or denied, to this
SID".

Source: `Objects and the File System — Ch11 §Security Descriptors`

## Access masks

Standard rights, applicable to any object, govern access to the object's control
information rather than its data:

| Right | Meaning |
| --- | --- |
| `DELETE` | delete access |
| `READ_CONTROL` | read the owner, group and DACL |
| `WRITE_DAC` | write the object's DACL |
| `WRITE_OWNER` | set a new owner |
| `SYNCHRONIZE` | use synchronisation objects on it |

Object-specific rights occupy the low bits and their meaning depends on the object type.

Source: `Objects and the File System — Ch11 §Access Masks`

## ACL inheritance

| Flag | Meaning |
| --- | --- |
| `CONTAINER_INHERIT_ACE` | inherited by container objects |
| `INHERIT_ONLY_ACE` | does not apply to the object the ACL is assigned to; can be inherited by children |
| `INHERITED_ACE` | marks an inherited ACE, so an operation that changes security across a hierarchy can modify it without touching directly-applied ACEs |
| `NO_PROPAGATE_INHERIT_ACE` | stops the inheritance from propagating further |
| `OBJECT_INHERIT_ACE` | inherited by non-container child objects |

The escalation pattern to look for: inherited permissions on a root directory make a
sensitive child directory writable to all users, so an attacker writes a file there that is
later loaded and run.

Source: `Objects and the File System — Ch11 §ACL Inheritance`

## Process and library loading

Historical DLL search order:

1. application load directory
2. current directory
3. system32 directory
4. system directory
5. Windows directory
6. directories in `PATH`

The attack: an attacker writes a malicious library with a system library's name into a
directory they control, coaxes the victim into running the application from there, and the
loader picks up the attacker's copy because the current directory is searched before the
system directories. Later platforms changed the order (SafeDllSearchMode searches the
system directory before the current directory) and added explicit search modes.

Check which protection the target platform applies, and what the code does to control the
search — a fully qualified path, a manifest, or a search-mode flag.

Source: `Objects and the File System — Ch11 §DLL Loading`

## File access and the registry

- File permissions on everything the installation creates or modifies.
- The file I/O API: creation dispositions, share modes, and whether a handle opened before
  a permission change keeps its access.
- Links: reparse points and hard links, and what the code does when a path resolves through
  one.
- Registry key permissions, and **key and value squatting**: a key created before the
  application creates it keeps whatever values the attacker put there, and
  `RegCreateKeyEx` reports through its disposition parameter whether it created the key or
  opened an existing one. Code that ignores the disposition cannot tell the two apart.
  Squatting is less likely than for other object types because keys are usually created at
  install time and the default hive permissions are strict — but services that store
  session state in the registry, and client applications, can still be exposed.

Source: `Objects and the File System — Ch11 §The Registry`

## Named pipes and mailslots

Squatting, from both sides:

- **Server.** A predictable pipe name with no check that the pipe already exists lets an
  attacker create it first and impersonate the server. A pool of pipes created with
  `ConnectNamedPipe` and the same `nMaxInstances` has a timing window between creation and
  connection. Creating a single instance with `CreateFile` is vulnerable the same way a
  file is when `CREATE_NEW` is not used; `CreateNamedPipe` is vulnerable when the open mode
  does not include `FILE_FLAG_FIRST_PIPE_INSTANCE`.
- **Client.** Connecting to a predictable name can connect to an attacker's pipe instead.
- **Permissions.** Check the security descriptor on the pipe and on the mailslot, and what
  the impersonation level allows the server to do as the client.

Source: `Windows II: Interprocess Communication — Ch12 §Pipe Squatting, §Mailslot Squatting`

## Window messaging

The messaging architecture provides no way to restrict or verify a message's source. The
original shatter attack sent `WM_PASTE` to a privileged process with a message pump on the
same window station to place a buffer in its address space, then `WM_TIMER` with the
buffer's address — the default handler treats that parameter as a function pointer and
runs it.

Filtering `WM_TIMER` is not a fix: many messages manipulate memory in the target process
or lead to execution, and each windowed process has its own vectors. The root cause is a
privileged process — usually a service — interacting with a potentially hostile desktop.
Check whether the service is configured as interactive at all.

Source: `Windows II: Interprocess Communication — Ch12 §Shatter Attacks`

## RPC

Areas to walk: connections and transports, the interface definition and the stubs generated
from it, application configuration files, the server's impersonation behaviour, threading,
and context handles.

**Context handles** are how RPC keeps state. RPC is stateless; a context handle is a token
the client supplies that the runtime translates back to a server-side pointer, so the
server can treat it as a `void *`. It is not an authentication mechanism: a handle can be
sniffed off the transport, exposed by another interface that does not use strict context
handles, or otherwise reach a malicious client. Do not use a context handle as proof that
the caller is who they were at logon.

Source: `Windows II: Interprocess Communication — Ch12 §Context Handles and State`

## COM, DCOM and ActiveX

Areas to walk: the DCOM application identity the server runs under; subsystem access
permissions and launch permissions; the access controls on each interface; impersonation in
DCOM and the level used; the MIDL-generated interfaces and the Active Template Library
wrappers; and, for ActiveX controls, what the control can do when a page instantiates it
and which zones are permitted to do so.

Source: `Windows II: Interprocess Communication — Ch12 §COM, §DCOM Access Controls, §ActiveX Security`
