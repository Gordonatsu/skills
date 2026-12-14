# Delivery

What to check before landing, and the writing rules behind each check. The
question is not "does it run" — the build gate already answered that — but
"what am I actually handing over, and would I put my name on it".

The expanded rules live in the `expert-delivery` skill; the duplication, coupling and reversibility checks live in the `dry-orthogonality-review` skill.

## The six checks

1. The documentation is built in, not bolted on.
2. The comments explain *why*, not *what*.
3. The names are honest.
4. Nothing in the file is maintained by hand that a tool should maintain.
5. The people receiving this know what to expect.
6. You would sign it.

---

## Documentation: build it in

Treat English as just another programming language. Documentation is not a
low-priority task to be squeezed in at the end; it is part of the development
process, and the way to make it cheap is to keep it close to the code and stop
duplicating effort.

All documentation is a mirror of the code. Where the two disagree, the code is
what matters — for better or worse. There are two kinds: **internal**
(comments, design and test documents) and **external** (anything shipped or
published, such as user manuals).

**Executable documents.** When the same information appears in a specification,
a database schema and a record structure, that is three copies to keep in step.
Choose one authoritative source, make it the model, and generate the other views
from it. If the source is plain text with markup, extraction is straightforward;
if it is a proprietary binary format, either script the word processor to export
tagged sections, or make the document subordinate to another representation and
regenerate it on every build rather than once at creation. The goal is always
to work on the model and have every view update automatically.

**Print it or weave it.** Paper documentation is out of date the moment it is
printed. Publish online with hyperlinks, and put a date stamp or version number
on every page so a reader can tell what is current. When the same content is
needed as a manual, a web page, online help and a slide deck, do not cut and
paste into four independent documents — presentation should be independent of
content, which is what a markup source plus stylesheets gives you.

**Technical writers.** Throwing material over the wall is a mistake. Whoever
writes the external documentation should work to the same principles: DRY,
orthogonality, model and view, automation.

---

## Comments

Comments should discuss **why** something is done — its purpose and goal. The
code already shows how, so commenting the how is redundant and duplicates
knowledge that will drift.

Use comments for what cannot be documented anywhere else: engineering
trade-offs, why a decision was made, which alternatives were discarded.

**What to have.** A simple module-level header. Comments on significant data and
type declarations. A brief per-class and per-method header describing how the
function is used and anything it does that is not obvious.

**What must not appear.**

| Do not write | Because |
| --- | --- |
| A list of the functions the file exports | Tools analyse the source and produce it accurately |
| A revision history | Source control is what that is for |
| A list of other files this file uses | Tools determine it more accurately |
| The filename | If it must appear, let the tooling maintain it — a rename should not mean editing headers |

**The owner's name should be there.** Not whoever edited it last, but the owner.
Attaching responsibility to source code does wonders for keeping people honest.
Let the editor insert copyright and legal boilerplate automatically.

---

## Names

Meaningless names — `foo`, `doit`, `manager`, `stuff` — cost every reader.
Misleading names are worse: a routine called `getData` that writes to disk will
be misread repeatedly, because the brain reads the name before it reads the
code.

Spell out `connectionPool` rather than `cp`. You will read the code hundreds of
times and write it a few. Encoding type information into variable names is
inappropriate in object-oriented systems.

---

## Expectations

An application is successful in the abstract if it correctly implements its
specification. In reality, success is measured by how well it meets the
expectations of its users. A project that falls below their expectations is a
failure however good the deliverable is; one that overshoots too far is a
failure too.

**Communicate throughout, not at the end.** Users arrive with a vision that may
be incomplete, inconsistent or technically impossible, and they have emotion
invested in it. As your understanding develops you will find places where their
expectations cannot be met, or are too conservative. Work with them towards a
common understanding of the process and the deliverable — including the
expectations they have not yet verbalised. This is not about controlling what
users hope for; it is about reaching a shared picture.

The two best tools for this are tracer bullets and prototypes. Both give the
user something they can see, and both let you practise communicating with each
other.

**Gently exceed expectations.** If you work closely with your users there will
be few surprises at delivery, and that is a bad thing. Surprise them — not
scare them, delight them. A little more than they expected pays for itself in
goodwill. Listen for clues about what would actually delight them: tooltip
help, keyboard shortcuts, a quick reference alongside the manual, colour,
log-file analysers, automated installation, integrity-checking tools, a splash
screen customised for their organisation. These are superficial enough not to
become feature bloat, and each one tells the user the team cared about real use.
Just do not break the system adding them.

---

## Sign your work

Craftsmen of an earlier age were proud to sign their work. Be proud of yours.

Anonymity, especially on a large project, is a breeding ground for sloppiness,
mistakes, sloth and bad code. It becomes easy to see yourself as a cog producing
lame excuses in status reports instead of good code.

Code must be owned, but it does not have to be owned by an individual — communal
ownership works when paired with practices that guard against the dangers of
anonymity. What you want is pride of ownership, not territory: do not jealously
defend your code against interlopers, and treat other people's code with
respect. Your signature should come to be recognised as an indicator of quality.
When people see your name on a piece of code they should expect it to be solid,
well written, tested and documented.

---

## Lineage

From Andrew Hunt and David Thomas, *The Pragmatic Programmer* (Addison Wesley,
1999): It's All Writing (Tip 67, Treat English as Just Another Programming
Language; Tip 68, Build Documentation In, Don't Bolt It On), Great Expectations
(Tip 69, Gently Exceed Your Users' Expectations), Pride and Prejudice (Tip 70,
Sign Your Work).
