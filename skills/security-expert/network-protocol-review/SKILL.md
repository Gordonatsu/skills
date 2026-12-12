---
name: network-protocol-review
description: Review code that parses or filters network packets — IP header validation, IP options and source routing, fragmentation and reassembly, UDP and TCP header and option processing, connection state and stream reassembly, packet-filter versus proxy firewall behaviour, stateful inspection and its layering problems, and spoofing exposure. Use for "review this packet parser", "IP fragmentation handling", "TCP state machine", "firewall rule and inspection review", or auditing a network appliance, VPN or proxy.
---

# Network Protocol Review

Code that parses packets takes a length field from a stranger and uses it to walk memory.
The consequences scale with where it runs: a failure in kernel mode or in an embedded
device is far more dramatic than the same failure in a userland process, but the checks are
the same. This skill covers the network and transport layers and the firewalls that sit on
them; application-layer protocols belong to `network-application-protocol-review`.

## 1. Audit IP header validation

- **Size.** A valid IP header is at least 20 bytes. Confirm the code checks the captured
  length before treating the buffer as a header, and that it does not then use the length in
  arithmetic that can overflow.
- **Header length.** The field is 4 bits and counts 32-bit words, so the maximum is 60
  bytes. Code that reads it as a byte count, or that trusts it to size a copy, is wrong.
- **Total length against captured length.** A total length larger than the bytes actually
  received means every later read is out of bounds.
- **Consistency.** Version, protocol, and the relationship between header length, total
  length and options all have to agree before the packet is passed upward.

## 2. Audit IP options

Options are variable-length elements appended to the header, at most 40 bytes. An option
is usually a one-byte type, a one-byte length, and data — with exceptions. Walk the option
list as untrusted input: check that the walk stays inside the header, that each option's
length is at least the header it claims and at most what remains, that an unknown option
type is handled, and that a zero or absurd length cannot cause an infinite loop.

## 3. Audit source routing

Loose and strict source routing both carry a list of addresses and a pointer byte marking
the next hop; each hop copies the next address over the destination and advances the
pointer. Check the bounds on the pointer, what happens when the list is exhausted, and —
the security question — whether a route that names an internal address is honoured or
dropped.

## 4. Audit fragmentation and reassembly

Fragments share an IP ID, are transmitted independently, and are reassembled only at the
destination; intermediate hops may fragment again. Review:

- the offset and length arithmetic, and whether a fragment can claim to extend past the
  datagram's total length;
- overlapping fragments, and whether the implementation takes the first, the last or
  rejects them;
- the reassembly buffer: its bounds, its timeout, and whether a flood of fragments can
  exhaust it;
- any virtual reassembly in a firewall or intrusion-detection system, which reassembles
  to inspect and therefore inherits every one of these problems.

## 5. Audit UDP

UDP is easily spoofed, and UDP data can be sent to broadcast and multicast addresses that
TCP cannot use. The practical rule: nothing sensitive may rely on a source IP address for
authentication over UDP. Check the length field against the bytes received, and what the
code does with a datagram that claims more or less than it carries.

## 6. Audit TCP

- **Connection identity** is the four-tuple of source and destination addresses and ports;
  the state lives in a transmission control block with eleven possible states. Review the
  state machine transitions and what each state permits.
- **Header and option processing** — the same bounds discipline as IP options.
- **Sequence numbers and the window.** Sequence numbers are seeded randomly per
  connection and exchanged in the handshake; the sliding window decides which sequence
  numbers the host accepts and how much it buffers before passing data up. Out-of-order
  data is saved until the holes are filled.
- **Stream reassembly.** The endpoint sees a byte stream, not records. Check what the
  stack hands the application when data arrives out of order, when a hole is filled late,
  and when the peer sends data beyond the window.
- **Initial sequence number generation** — predictable ISNs make connection spoofing
  practical.

## 7. Audit firewall behaviour

- **Packet filter versus proxy.** A packet filter processes each packet at a low level and
  routes or drops it. A proxy terminates the connection on the firewall host, validates it
  against policy in a userland program, and opens its own connection to the destination,
  relaying and possibly inspecting the data. The trade-offs are about where the validation
  happens and how much of the stack the firewall has to trust.
- **Stateless versus stateful.** A stateless filter judges each packet alone; a stateful one
  tracks connections. Check what state is kept, how it expires, and whether a state entry
  can be created by a packet that should not have been allowed.
- **Stateful inspection is where the layering problems live.** The firewall peeks at
  application data inside packets it does not fully process — the classic case is parsing
  an FTP `227 Entering Passive Mode (x,x,x,x,y,y)` response out of the payload to open a
  temporary hole, with pointer arithmetic over attacker-influenced bytes. Any such parser
  is an application-layer parser with none of the surrounding checks, and its bounds,
  encoding handling and error paths deserve the full treatment.
- **Directionality.** Check that the filter distinguishes which side initiated the
  connection, and that it does not treat a response-looking packet as permission to open
  state.

## 8. Audit spoofing exposure

Firewalls make spoofing decisions from the interface a packet arrives on, so a spoofed
packet and a genuine one arriving on the same interface are indistinguishable. A rule that
trusts a specific external host can be satisfied by any attacker who puts that host's source
address on a packet — the attacker does not see the reply, which may not matter. Check every
trust rule that keys on a source address, and ask what an attacker gains without seeing the
response: state creation, a blind write, or a hole opened in the filter.

## Output

For each finding: the layer and field, the packet or sequence that triggers it, the check
that is missing or the arithmetic that fails, what the code does with the resulting value,
what an attacker gains, and the fix — a bound, a validation, a state-machine correction, or
removal of the trust rule.

## Related skills

- `network-application-protocol-review` — the application layer, including the protocol
  parsers a firewall peeks at.
- `c-language-vulnerability-review` — the length and conversion arithmetic underneath
  every parser here.
- `memory-corruption-review` — what a parser's out-of-bounds read or write buys.
