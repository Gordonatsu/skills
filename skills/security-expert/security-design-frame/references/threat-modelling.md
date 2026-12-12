# Threat modelling procedure

A five-phase process for finding design flaws and deciding what to review first. It works
best during design or refactoring and can be updated as the system changes, but it can also
be applied to a finished application to evaluate its exposure. It is one component of a
complete review — the implementation and operational reviews still have to happen.

The phases:

1. Information collection
2. Application architecture modelling
3. Threat identification
4. Documentation of findings
5. Prioritising the implementation review

Source: `Design Review — Ch2 §Threat Modeling`

## 1. Information collection

Compile everything about the application before deciding what is security relevant. By the
end of this phase you should be able to name:

| Item | What it covers |
| --- | --- |
| **Assets** | anything of value to an attacker — data in the application or its database, and capabilities such as running code on the target |
| **Entry points** | every path an attacker can use to reach the system: listening ports, RPC endpoints, submitted files, any client-initiated activity |
| **External entities** | every user class and external system that talks to the application through those entry points |
| **External trust levels** | the privileges each external entity is granted |
| **Major components** | the structure of the design, internal and external, which the model then decomposes |
| **Use scenarios** | every way the system can be used, authorised and unauthorised |

Sources: developer interviews, developer documentation, standards documentation, source
profiling and system profiling. When you interview developers, be clear that the goal is to
improve their application, and verify what you are told against the implementation — the
developers' own misconceptions are often part of the problem.

Source: `Design Review — Ch2 §Information Collection`

## 2. Application architecture modelling

Build a model of how the components relate — a data flow diagram is the usual artefact —
and decompose the components far enough to isolate their security-relevant considerations.

## 3. Threat identification

Use **attack trees**. The root node states the attacker's objective; each level below it
breaks that objective into ways of achieving it, until the leaves are concrete attacks. An
attack tree is not built in a vacuum: walk the data flow diagram and derive the tree from
the flows and trust boundaries it shows.

## 4. Documentation of findings

Each threat gets a summary:

| Field | Content |
| --- | --- |
| Threat | the name of the threat |
| Affected component | where it applies |
| Description | what the attacker does and what makes it possible |
| Result | what the attacker gains |
| Mitigation strategies | the concrete changes that remove it |

Then rate the risk. The DREAD scheme balances exposure and damage across five
characteristics — **damage potential**, **reproducibility**, **exploitability**,
**affected users** and **discoverability** — and combines them into an overall score. Any
rating works as long as it captures both how easy the vector is to exploit and how much
damage a successful exploit does; add the factors your environment and business actually
care about.

Source: `Design Review — Ch2 §Documentation of Findings`

## 5. Prioritising the implementation review

List the components at a level of decomposition that suits the size of the application, the
number of reviewers and the time available — start high, with a handful of components.
Add each threat summary's risk score to the component it affects. Review from the highest
total downwards, and when time or budget forces a cut, cut from the lowest.

The scores are a guide, not a rule. An experienced reviewer will often prioritise from
experience with similar applications, and the two usually agree — but when you have a
reason to follow a better plan, follow it.

Source: `Design Review — Ch2 §Prioritizing the Implementation Review`
