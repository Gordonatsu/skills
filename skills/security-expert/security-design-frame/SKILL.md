---
name: security-design-frame
description: Judge whether a security control is real or theatre by separating policy, mechanism, assurance and incentive, and naming the opponent. Use before designing a control, when breaches keep happening anyway, or for "threat model", "who would attack this".
---

# Security Design Frame

Security engineering is building systems that stay dependable in the face of malice, error or mischance. Software engineering makes things happen; security makes things *not* happen. Most failures come from protecting the wrong thing, or the right thing in the wrong way.

Run any design, control or security claim through four pillars. A weakness in any one makes the whole thing unreliable, however strong the other three are.

## 1. Policy — what are you supposed to achieve?

State the property in one sentence, as an outcome rather than a mechanism. "Only the account owner can move money out" is a policy. "We use AES-256" is not.

- What exactly must not happen? Write it as a negative.
- Who is the policy for, and who is it against?
- Is the policy written where implementers can see it, or is it folklore?
- Does it survive contact with the real workflow, or does it assume people behave ideally?

A policy failure looks like a breach where every mechanism worked as designed. Airport screeners who stopped every gun and explosive in 2001 were not a mechanism failure — knives were permitted.

## 2. Mechanism — what machinery implements it?

Ciphers, access controls, tamper-resistant hardware, rate limits, approvals. Map each mechanism to the policy clause it serves.

- Which mechanism implements which clause? Any clause with no mechanism is a wish.
- Does the mechanism cover the whole path, or only the part that was easy?
- Does it depend on a default, a config flag or a library setting a caller can get wrong?
- What does it do when its own assumptions break — network partition, clock skew, expired key, deleted user?

## 3. Assurance — how much reliance can you place on it?

Assurance is not "it exists" or "it passed a test". It is how well the mechanism works, how well the mechanisms work together, and how much evidence you have for either.

- Has anyone hostile tried to break this? Friendly review by people who want it to pass is close to worthless.
- What evidence exists, and who produced it? Vendor-paid evaluation is evidence about the vendor's diligence, not about the product.
- Was the *design* reviewed, or only the implementation?
- What changed since the evidence was produced? Mechanism plus environment drift is the commonest silent failure.
- Where does the evidence stop? A proof covers the part that was proved and tells an attacker where not to look.

## 4. Incentive — who wants this to work, and who wants it to fail?

Every system has guards and attackers, and both respond to incentives rather than intent. Run this against the guard: the guard is the one you control.

- Who pays when it fails? If the guard is not the one who bears the loss, expect the guard to be weak.
- Does finding a problem cost the finder more than fixing it would have? Then problems stay hidden.
- Is the control visible or effective? Visible controls win budgets; effective ones often do not.
- Does the attacker face a cost, or only an opportunity? Crime evolves wherever it can scale.

Read `references/incentive-check.md` for the recurring patterns where guards are rewarded for not guarding.

## 5. Name the system you actually mean

"System" can mean a component, or a component plus OS, plus applications, plus IT staff, plus internal users, plus customers. Confusion between those levels is a fertile source of vulnerabilities: products get certified as secure at the hardware level and break badly once a real application runs on them.

State which level you are reviewing, then ask which level the failure would actually occur at. Ignoring the human layers is one of the largest causes of security failure.

## 6. Get the vocabulary right

Sloppy terms hide real design gaps.

| Term | Use it to mean |
|---|---|
| **Subject** | A physical person, in any role: operator, principal, victim |
| **Principal** | Anything participating in the security system — a subject, a role, a device, a channel, or a compound such as "Bob acting for Alice" |
| **Group** | A set of principals |
| **Role** | A set of functions assumed by different people in succession |
| **Identity** | A correspondence between two names saying they refer to the same person or equipment — not a synonym for "name" |
| **Secrecy** | The effect of mechanisms that limit who can access information |
| **Confidentiality** | An obligation to protect someone else's secrets |
| **Privacy** | The right to protect your own personal information and personal space |

Two distinctions that change review outcomes:

- **Trusted is not trustworthy.** A trusted component is one whose failure breaks the policy. A trustworthy one is one that will not fail. A system can be trusted and untrustworthy at the same time.
- **Groups are not roles.** "The on-call engineer" is a role; "the platform team" is a group. Access rules that conflate them break when people rotate.

## 7. Name the opponent

You cannot defend against everything and still do useful work at a reasonable cost. Classify by motive, then by capability, opportunity and how the attack would scale.

Read `references/opponent-profiles.md` for the four opponent classes and what each does in practice.

## 8. Place the flaw, then model the system

The pillars tell you whether a control is real. Two references carry the review instruments
that sit underneath them:

- `references/vulnerability-classes.md` — the design, implementation and operational
  classes, the gray areas between them, and the six common threads (input and data flow,
  trust relationships, assumptions and misplaced trust, interfaces, environmental attacks,
  exceptional conditions) that decide where flaws surface.
- `references/threat-modelling.md` — the five-phase procedure: information collection,
  architecture modelling, threat identification with attack trees, documentation with risk
  ratings, and prioritising the implementation review.

Use the classes to say what kind of finding you have and the threads to decide where to look
next. Use the procedure when the review needs a model of the system rather than a verdict on
a control.

## Output

Produce four short verdicts, one per pillar, each marked **holds**, **weak** or **unverified**:

- **Policy** — the property in one sentence, and whether anything states it.
- **Mechanism** — which mechanism serves which clause, and what is uncovered.
- **Assurance** — what evidence exists, who produced it, what has changed since.
- **Incentive** — who bears the loss, and whether finding problems is rewarded.

Then name the opponent class and the single weakest link. Do not recommend a control until you have said which pillar it strengthens — a control that strengthens no pillar is theatre.

## References

- `references/opponent-profiles.md` — the four opponent classes, their methods, and how attacks scale.
- `references/incentive-check.md` — recurring patterns where guards are rewarded for not guarding, and what to do about it.
- `references/vulnerability-classes.md` — the design, implementation and operational classes, their gray areas, and the six common threads.
- `references/threat-modelling.md` — the five-phase threat-modelling procedure and how it prioritises an implementation review.

## Related skills

- `api-business-logic-review` — concrete API abuse patterns (trust assumptions, documentation that states a rule instead of enforcing it, client-supplied flags the server believes) for when the control under review is an API feature.
