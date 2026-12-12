---
name: operational-security-review
description: Review a deployment rather than the code — attack surface and hardening, insecure application and platform defaults, install-time permissions, unnecessary services, secure channels beyond the login, spoofing and identification, host-based measures such as restricted accounts and chroot, and network segmentation as a trust boundary. Use for "harden this host or service", "review the deployment rather than the code", "is this server exposure safe", or checking what a system exposes besides its application.
---

# Operational Security Review

Operational vulnerabilities usually appear because the attack surface is exposed
unnecessarily, not because the code is wrong. This review looks at the deployed system:
what it exposes, what it ships with, what the platform does on its behalf, and what
protections surround it. Configuration of an HTTP API itself — headers, methods, CORS,
debug routes — belongs to `api-security-misconfiguration`; this skill covers the host and
the network around it.

## 1. Map the attack surface, then cut it

The attack surface is every entry point that provides access to an asset. At this stage
how access is mitigated does not matter — list where the surface is, then look for what
can be removed. Hardening a specific platform is its own discipline; what you are looking
for here is the general failure: software deployed with more exposure than it needs.

## 2. Check the defaults

Two layers of defaults matter.

- **Application defaults** — any option that reduces security or widens the attack surface
  without the user's explicit consent: prompting for a password versus shipping one,
  enabling a secure transport mode, enforcing access control out of the box.
- **Platform defaults** — file and object permissions set by the installer, the request
  methods the platform allows, the directory the software lands in.

The portability trap is the common one: software built to run on many platforms has to
pick defaults that are safe everywhere, and a setting that is safe on one operating system
is not necessarily safe on another. Check each deployment target, not the one you develop
on. A related failure is an install path that inherits permissive directory permissions —
an interpreter installed directly off a drive root, where any user can write, lets an
attacker drop a replacement library that the loader picks up before the system copy and
run it under a more privileged account.

## 3. Check access control as deployed

Internally an application may carry its own access control or use the platform's.
Externally it depends entirely on what the host operating system provides. Review the
permissions of every file and object the installation creates or modifies, including ones
set after installation, and check what those permissions inherit.

## 4. Check services and channels

- **Unnecessary services.** Anything listening that the application does not need is
  attack surface with no business being there.
- **Secure channels.** A channel is secure when only the right parties can read or alter
  what it carries — an encrypted link, or a named pipe with correct access control.
  The subtle failure is protecting only the login: a password sent over TLS followed by a
  session key sent in the clear hands the attacker the session. Decide per transaction
  class what the channel must protect, and be explicit when a weaker guarantee is a
  deliberate business choice.

## 5. Check spoofing and identification

Assume any network connection can be impersonated; the base protocols provide nothing to
prevent it. The practical checks:

- A certificate signed by an authority the client does not already trust gives the client
  no basis to detect a spoofed server. A self-signed certificate is reasonable on an
  intranet where you control every client, and a man-in-the-middle invitation on the public
  internet.
- The name on the certificate is compared against the server's DNS name; check that it
  matches for every name the service answers on.
- Identification that relies on a network address, a MAC address or an ARP entry is
  identification an attacker on the segment can forge.

## 6. Check host-based measures

- **Permissions** on every file and object the installation touches, as deployed.
- **Restricted accounts.** A service account limits the impact of a compromise rather than
  preventing it: no network access it does not need, no default group membership, no
  interactive shell. Give one account to one service — processes sharing an account share
  trust implicitly. Do not assume the account is harmless: presence on the host is enough
  to springboard to other systems.
- **Chroot jails** confine a process to part of the file system. Check what the jailed
  process can still reach.
- Remember that every protective measure is itself software with its own vulnerabilities
  and its own attack surface.

## 7. Check network-based measures

Segmentation is how a network enforces trust boundaries, and the layer at which a
boundary is enforced decides how much it is worth: enforce as low as practical, then let
each higher layer reinforce it.

- **Physical layer** — keeping the medium out of attackers' hands. Wireless inverts this:
  anyone in range is on the segment, so encryption and authentication have to do the work
  the physical layer cannot.
- **Data link layer** — preventing spoofing and sniffing. ARP spoofing against a switch
  lets an attacker impersonate a host or capture traffic destined for another; address
  filtering helps but should never be the only control.
- Higher layers add authentication and encryption; check they are actually terminating
  where you think they are.

## Output

For each finding: the component and where it is exposed, what an attacker reaches through
it, the default or configuration that causes it, whether it is a deliberate trade-off or an
oversight, and the concrete change — remove the service, change the default, tighten the
permission, move the boundary.

## Related skills

- `api-security-misconfiguration` — headers, transport, defaults, methods, debug
  leftovers, uploads and cross-origin policy on an HTTP API.
- `api-attack-surface-inventory` — enumerating the routes, hosts and versions an API
  actually exposes.
- `security-design-frame` — whether the control you are reviewing is real or theatre.
