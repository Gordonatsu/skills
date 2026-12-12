---
name: network-application-protocol-review
description: Review an implementation of an application-layer protocol or a file format — collecting documentation, identifying the elements of an unknown protocol, matching implementation types to the wire format, verifying data against forgery, checking explicit and implicit access to system resources, and the specific hazards of HTTP parsing, ISAKMP, ASN.1 encodings and DNS. Use for "review this protocol parser", "ASN.1 decoding", "DNS spoofing", "this service speaks a protocol I don't know", or auditing a custom wire format.
---

# Network Application Protocol Review

A protocol implementation is a parser that trusts a stranger. The same method applies
whether the input arrives over a socket or in a file: learn the format, find where the
implementation's assumptions and the format's flexibility disagree, and check what the
program does with system resources once it has the data.

## 1. Collect documentation first

Read the specification — an RFC or equivalent — even when you think you know the protocol;
it shows where things are likely to go wrong and how the protocol was meant to behave. For
a proprietary protocol with no specification, search for prior reverse-engineering work
before starting your own.

## 2. Identify the elements of an unknown protocol

Two routes, with different costs:

- **Observe the traffic** — fast, but you only see what the implementation emits.
- **Reverse-engineer the application** — slower and more thorough, and sometimes
  impractical.

Either way, build a list of the message types, the fields in each, their lengths and units,
and what the implementation does with each field.

## 3. Match the implementation's types to the protocol

For every field, compare what the wire format allows with what the code assumes: the
integer width, signedness and endianness; whether a length counts bytes, octets, elements
or characters; whether a field can be absent, repeated or indefinite; and what value the
code uses when the field is out of range. Disagreements here are the length bugs and the
sign bugs that become memory corruption downstream.

## 4. Check data verification

Two questions decide what protection the protocol needs:

- Is it dangerous for a third party to read the data in transit? If yes, it needs
  confidentiality.
- Could forged or modified data breach the receiver? If yes, it needs verification.

Forgery is mostly a UDP problem — TCP is generally treated as adequate protection against
forged messages — while modification is an issue over both. A well-known protocol does not
exempt an implementation: the protocol can be sound and the implementation still weak, as
with a DNS client whose transaction ID is not random enough.

## 5. Check access to system resources

- **Explicit access** is part of the protocol's purpose — HTTP serving files, a registry
  service over RPC — and usually has a security model around it.
- **Implicit access** is the implementation's own doing: a request field used to build a
  registry key, a filename, a command line. It is rarely mentioned in the specification and
  is usually far less protected, because nobody designed a model for it.

List every place a client value reaches a system resource, and treat the implicit ones as
the findings.

## 6. HTTP

- **Header parsing.** Headers are name-value pairs and unknown ones are ignored, so the
  parsing is simple — except folded (multiline) headers, where a server that assumes a
  maximum header size can copy past its buffer.
- **Accessing resources.** The classic is concatenating a request path onto a document root
  with no handling of `../`, and the variant is decoding the path after the check, so an
  encoded traversal slips through.
- **Utility functions and posting data.** Treat the helpers that normalise, decode and
  concatenate as part of the trust boundary, and check what posting data does with the
  content it accepts.

## 7. ISAKMP

Review the payload handling and the payload types the implementation accepts, and check
the cryptographic modes it supports. Aggressive mode with preshared keys has a known
key-recovery exposure; an implementation that supports it and uses weak secrets inherits
that. Beyond that, the practical check is conformance to the specification — which is
usually sound, since the implementation has to interoperate.

## 8. ASN.1

ASN.1 underlies certificate and key encoding, Windows authentication messages and SNMP.
BER is deliberately ambiguous: an object can be encoded several ways, which is what makes
it flexible and what makes parsers wrong. Walk the four components — identifier, length,
content, end-of-contents — and ask:

- how the tag is decoded when the tag number does not fit the short form and continuation
  bytes follow;
- how the length is decoded, including indefinite lengths and the end-of-contents marker;
- what bounds the parser places on nesting and on total length before it allocates;
- what happens when a length says more than the buffer holds, or less than the header
  itself.

CER, DER, PER and XER each remove or add flexibility, and the same questions apply to
each: what bounds the decoder, and what does it do when a length or a nesting depth
exceeds what the code expects.

## 9. DNS

- **Names** travel as a sequence of labels — a one-byte length followed by that many bytes,
  terminated by a zero-length label — with an optional compression scheme where the top two
  bits of a length byte mark a pointer into the packet. The pointer scheme is what makes
  name decoding dangerous: a pointer can point backwards, forwards or at itself, and a
  decoder that follows pointers without bounding them loops or reads outside the packet.
- **Length variables** are 8 or 16 bits, so sign extension and truncation are the recurring
  bugs: a 16-bit length read into a signed field and then used as a size.
- **Spoofing and cache poisoning.** DNS assumes trust, so forged responses are severe.
  Check how random the transaction ID is, whether the implementation validates the source
  port and the response, and whether it accepts authority and additional records that
  delegate a name it did not ask about.

## Output

For each finding: the field or message and where it is parsed, the value that triggers the
problem, the assumption the code makes that the format allows to be violated, what the
program does next, what an attacker gains, and the fix — a bound, a validation, a type
change, or removal of the implicit resource access.

## Related skills

- `network-protocol-review` — the IP, TCP and UDP layers underneath, and firewall behaviour.
- `string-metacharacter-review` — encoding and decoding order, which is where traversal
  and evasion bugs live.
- `memory-corruption-review` — what a parser's length bug buys the attacker.
