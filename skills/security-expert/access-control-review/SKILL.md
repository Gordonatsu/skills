---
name: access-control-review
description: Review authorization end to end — policy model, mechanism layer, reference-monitor properties, confused deputy, race conditions, confirmation fatigue, and object- and function-level checks on API endpoints. Use for permission code, multi-tenant separation, endpoints that take identifiers, "is this authz model sound", "can a user read another user's record".
---

# Access Control Review

Access control limits the damage that can be done by particular groups, users and programs, whether through error or malice. It operates at several levels at once — hardware, operating system, middleware such as browsers, and applications. Higher-level mechanisms are more expressive and also more vulnerable, for reasons ranging from intrinsic complexity to implementer skill.

The main function is damage limitation, not secrecy. Review it that way.

## 1. Find the policy before the code

A top-down approach runs threat model → security policy → security mechanisms, and the middle step is the one that gets neglected. A security policy model is a succinct statement of the protection properties the system must have, typically writable in a page or less. Its primary function is to communicate.

If the only policy artefact is corporate platitudes — "data shall be available only to those with a need-to-know", "all staff shall obey this policy" — then there is no policy. Those statements dodge who determines need-to-know and how, mix levels of abstraction, leave the mechanism implied, and never say who detects a breach.

Read `references/policy-models.md` before reviewing any system that classifies, labels or compartments data.

## 2. Name the layer and the mechanism

State where each decision is made and by what class of mechanism:

| Mechanism | What it is | What to watch |
|---|---|---|
| Groups and roles | Sets of principals vs sets of functions assumed in succession | Conflating the two breaks when people rotate |
| Access control lists | The object lists who may touch it | Scale, revocation, and who can edit the list |
| Capabilities | The subject carries a token granting access to an object | Delegation, revocation, and tokens that outlive their purpose |
| DAC | The owner grants access | The owner can be the attacker |
| MAC | A system-wide policy the user cannot override | Becomes isolation rather than sharing; see the lattice discussion |
| Sandboxing | Restricting what a process may reach | The sandbox boundary and its escape surface |
| Virtualisation | Isolation by hypervisor | Side channels and microarchitectural attacks cross it |

Access control at the application layer is the most expressive and the most likely to be wrong. Do not assume a lower layer compensates.

## 3. Check the reference monitor

Whatever enforces the policy is the reference monitor. It needs three properties:

- **Mediation** — every access goes through it. A path that bypasses it is the whole finding.
- **Tamper resistance** — it cannot be modified by the principals it governs. If the trusted computing base can be corrupted, malware delivers the entire system to the attacker, for example by issuing an unauthorised clearance.
- **Verifiability** — it is small and simple enough to be analysed. A reference monitor the size of an application is not a reference monitor.

If a component's failure would break the security policy, it is *trusted*. That is a statement about consequence, not about whether it deserves the trust.

## 4. Walk the failure catalogue

Read `references/failure-catalogue.md` and record a verdict for each class: applies, does not apply with reason, or not examined.

- Memory safety — buffer overflows, use-after-free, string termination
- Input sanitisation — injection into a different grammar
- Race conditions — check and use in separate steps
- Control-flow attacks — return-oriented and block-oriented programming
- Microarchitectural side channels — speculative and out-of-order execution
- User interface failures — Trojan horses, confused deputy, confirmation fatigue
- Environmental creep — the model outliving the environment it was built for

The catalogue names each class and explains why it matters; it does not carry the procedure. When memory safety applies, run `memory-corruption-review` for the overflow classes, the exploitability questions and the mitigations.

## 5. Check least privilege and safe defaults

- Does each program hold only the privilege it needs? Applications demanding to run as root, out of laziness or to collect data they should not have, is a finding in itself.
- Is the default configuration safe, and is the easiest way of doing something also the safe way? Many systems ship dangerous defaults and expose interfaces that should not exist.
- Does privilege escalate through delegation? If A acts for B and A's authority exceeds B's, you have a confused deputy.

## 6. Check environmental creep

Mechanisms that worked adequately in their original environment often fail in a wider one, and the change is gradual enough that nobody sees it coming. Unix was designed for a single machine shared by skilled, trustworthy people in one laboratory, where the security mechanism's job was to contain mistakes. Fifty years of extension later it is running code from millions of authors on billions of devices operated by people who may be unskilled, capable and hostile.

List every assumption the access-control model makes about who operates the machine, who writes the code, and who the users are. Then ask which of those has already changed.

## 7. Check that the mechanism is usable

Many technical security failures are due at least in part to the poor usability of the protection mechanisms developers are expected to use. Crypto APIs induce unsafe defaults; access control is just as bad. If the mechanism is easy to get wrong, it will be got wrong, and the finding is in the mechanism as much as the call site.

## 8. Check object- and function-level authorization on APIs

Design review misses the commonest API authorization failure: an endpoint that authenticates the caller and then loads a record by identifier without checking that the caller owns it. Read `references/api-object-authorization.md` and walk it against every endpoint that takes an identifier — in the path, query, body or headers — and every endpoint that performs a privileged action.

Record a verdict per endpoint: ownership checked, not checked, or not examined.

## Output

For each finding: the policy property that fails, the concrete path an attacker takes, the layer and mechanism involved, severity, and the minimal fix.

State which failure classes you checked and found not to apply, and which you could not assess. Do not report "no authorization issues" on the basis of reading the happy path.
