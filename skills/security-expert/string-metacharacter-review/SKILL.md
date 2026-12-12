---
name: string-metacharacter-review
description: Review string handling and metacharacter mechanics in code — unbounded and bounded C string functions and their traps, embedded delimiters and second-order injection, NUL injection between counted and NUL-terminated languages, truncation that drops a security-relevant suffix, format strings, shell metacharacters, Perl open() mode characters, escaping and filter evasion, and Unicode conversion. Use for "can this filter be bypassed", "is this path handling safe", "format string bug", "NUL byte in a filename", or reviewing escaping and encoding logic.
---

# String and Metacharacter Review

Two different things go wrong with strings. The first is mechanical: a copy that does not
know how big the destination is. The second is interpretive: data that carries characters
the consumer treats as syntax. This skill covers the mechanics — the string functions, the
delimiters, the encodings and the filters. Testing whether a given endpoint can be made to
execute an injected payload is `api-injection-review`'s job; here you are checking that the
handling itself is sound.

## 1. Audit the C string functions

**Unbounded families** — the copy does not consider the destination size at all. Examine
every call site and decide whether the code path can be reached with a source longer than
the destination. `scanf`/`sscanf` with `%s` are the same problem in parsing form: each
`%s` field must have a buffer large enough for whatever the stream supplies.

**Bounded families** — the length parameter is the whole defence, so verify it is the
destination's real size and not a nearby number. The usual causes of a wrong length are
carelessness, erroneous input, a length miscalculation, an arithmetic boundary condition,
or a converted data type. A bounded function called with the wrong bound is an unbounded
function.

**Platform differences.** `snprintf` and `vsnprintf` behave differently: on Windows a
truncated write returns -1 and does not guarantee NUL termination; on UNIX the buffer is
always NUL-terminated and the return value is the length that *would* have been written.
Code written for one platform and ported to the other, or built for both, breaks here.

**Common text-processing issues.** Look for loops that copy until a delimiter with no
destination check, and for **character expansion** — encoding special characters for
output produces a string longer than the input, and the expanded form is what has to fit.

## 2. Audit delimiter and terminator handling

- **Embedded delimiters.** If user input is written into a format that uses a delimiter —
  `user:password` lines, CSV, a config file — input containing the delimiter or the record
  separator creates a record the author never intended. The interpretation may happen much
  later, after the data has been stored: a second-order injection.
- **NUL injection.** C treats NUL as the string terminator; counted-string languages such
  as Java, PHP and Perl do not. A NUL inside a filename that passed an extension check in
  a counted language reaches a C or OS call and terminates the string early, so the
  extension the filter required simply disappears. This applies even in a managed runtime,
  because file operations eventually reach the operating system.
- **Truncation.** Replacing `sprintf` with `snprintf` removes the overflow and can add a
  new problem: a username that fills the buffer leaves no room for the `.txt` suffix, so
  the attacker chooses the extension and the file is later served as something else
  entirely. File paths are the common case — truncation can cut off any component a
  security decision depended on.

## 3. Audit each metacharacter format

- **Paths.** Separators, `..`, and the difference between what the filter sees and what
  the OS resolves.
- **C format strings.** Any `printf`, `err` or `syslog` family call whose format string
  contains untrusted input. Specifiers without arguments read the stack; `%s` dereferences
  whatever pointer it finds there; `%n` writes the count of characters output so far
  through a pointer argument, which turns the bug into a write primitive.
- **Shell metacharacters.** Running a program through `system()` or `popen()` hands the
  string to a shell; running it through `execve` or `CreateProcess` with an argument array
  does not. The shell route is where separators and quotes become commands.
- **Perl `open()`.** The two-argument form reads mode characters at the start or end of
  the filename, and a leading or trailing pipe means the argument is a command, not a
  file.
- **SQL.** Quote handling, and whether the value is parameterised rather than escaped.

## 4. Audit the filter itself

**Eliminating** metacharacters removes or rejects them; **escaping** keeps the data and
neutralises the syntax by prefixing an escape character. Both fail the same way: the
escape character itself is not handled. A filter that escapes quotes but not the backslash
lets an attacker submit a backslash before a quote, so the filter's own escape is consumed
and the quote survives.

**Evasion.** Encoded data can slip past a filter that inspects the plain form. Work this
procedure:

1. Find every place where escaped or encoded input is decoded.
2. Find the security decision made on that input.
3. If decoding happens *after* the decision, the check can be bypassed.

The more times data is transformed between input and use, the more places there are to
fool the logic. HTTP percent-encoding and the two-byte `%u` Unicode form are the standard
smuggling routes; also check case folding, whitespace collapsing and duplicate decoding.

## 5. Audit Unicode conversion

Windows stores strings internally as UTF-16 and converts at the boundary through
`MultiByteToWideChar` and `WideCharToMultiByte`. The classic error is passing the
destination buffer's size **in bytes** where the function wants a count of wide
characters, which lets it write twice the space that was allocated. The same unit confusion
appears wherever a length means characters in one place and bytes in another.

## Output

For each finding: the call or filter and its location, the destination or consumer it
feeds, the input that reaches it, what the handling does wrong (wrong bound, missing
terminator, unescaped escape character, decode after decision, unit confusion), what the
attacker gains, and the fix — the correct bound, the right encoding boundary, or
parameterisation instead of escaping.

## Related skills

- `api-injection-review` — the request-level procedure for confirming that an endpoint
  can actually be driven to execute an injected payload.
- `c-language-vulnerability-review` — the conversions and arithmetic that produce a wrong
  length in the first place.
- `memory-corruption-review` — what the overflow that follows buys the attacker.
