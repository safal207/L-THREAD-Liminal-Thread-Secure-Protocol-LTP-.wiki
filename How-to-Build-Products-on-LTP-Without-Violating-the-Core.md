# LTP Wiki — Building on LTP Without Violating the Core

This page defines what is allowed and what is forbidden when building
products, platforms, or agents on top of LTP.

The goal is simple:

Enable innovation  
without breaking continuity.

---

## The core rule (read this first)

LTP must never decide outcomes.

It may only decide the admissibility of transitions.

If this rule is broken, the system is no longer LTP-compatible.

---

## What LTP provides (and must remain intact)

Any product built on LTP may rely on the following invariants:

- Orientation snapshots (frozen, replayable)
- Continuity checks between states
- Temporal permission and deferred execution
- Localized failure (errors do not propagate globally)
- Reversibility of steps (when possible)
- Separation between protocol and business logic

These invariants are non-negotiable.

---

## What product builders are free to implement

On top of LTP, you may freely build:

- AI agents and multi-agent systems
- Decision engines and planners
- Memory systems (short-term and long-term)
- Ethical layers and policy engines
- Financial, medical, or governance logic
- UI, UX, personalization, and analytics
- Model orchestration and routing

LTP does not restrict what you build.  
It only restricts where decisions live.

---

## Where decisions must live

All decisions must exist outside the protocol, for example:

- In application code
- In agents
- In models
- In human-in-the-loop systems
- In external policy layers

LTP only answers questions such as:

- “Is this transition coherent?”
- “Does this violate continuity?”
- “Is execution permitted at this time?”
- “Can we safely resume from here?”

---

## Forbidden patterns (hard no)

The following patterns violate the LTP core:

❌ **Embedding goals inside LTP**  
LTP must not know *why* something is done.

❌ **Optimizing for outcomes inside LTP**  
No scoring, ranking, rewards, or utility functions.

❌ **Using LTP as an agent brain**  
LTP is not cognition.  
It is orientation.

❌ **Letting LTP mutate business state**  
LTP may observe and validate — never mutate domain data.

❌ **Silent expansion of scope**  
If LTP starts “helping” with decisions, it is already broken.

---

## The correct mental model

Think of LTP as:

- a railway gauge, not a train
- a gyroscope, not a motor
- a spine, not muscles
- a continuity witness, not an executor

It ensures the system remains the same system over time  
even as everything else changes.

---

## Safe integration checklist

Before shipping a product on top of LTP, ask:

- Can I remove LTP and still see the same decisions?
- Does LTP only block or allow transitions — nothing more?
- Are failures local and replayable?
- Can I explain LTP behavior without referencing goals?

If the answer is “yes” — you are aligned.

---

## Why this separation matters

Most complex systems fail because:

- decisions leak into infrastructure
- infrastructure starts optimizing
- context silently mutates
- recovery becomes impossible

LTP exists to stop that drift.

---

## Closing statement

LTP is intentionally minimal.

Its power does not come from intelligence,  
but from restraint.

Everything meaningful grows on top —  
not inside.