# LTP Glossary  
### Canonical terms and precise meanings

This glossary defines the exact meaning of core terms used in LTP.
Words here are not metaphors.
They are protocol primitives.

Misunderstanding these terms leads to incorrect implementations.

---

## Orientation

Orientation is the system’s position in time.

It represents:
- where the system currently is
- what transitions are admissible next
- which constraints remain active

Orientation is not:
- a goal
- a decision
- a preference
- a prediction

Orientation answers:
“Where are we, relative to where we were?”

---

## Continuity

Continuity is the preservation of identity across time.

A system is continuous if:
- transitions are explainable
- state evolution is traceable
- recovery is deterministic

Continuity does not require correctness.
It requires coherence.

---

## Transition

A transition is a boundary between states.

Each transition:
- has a source orientation
- has a target orientation
- is validated before execution

Transitions are never implicit.

If a change happens without a transition,
LTP compatibility is broken.

---

## Admissibility

Admissibility is permission to transition.

A transition is admissible if:
- it preserves continuity
- it respects constraints
- it does not violate temporal invariants

Admissibility does not mean “good” or “optimal”.
It only means “allowed”.

---

## Orientation Snapshot

An orientation snapshot is a frozen record of orientation.

It must be:
- immutable
- replayable
- explainable

Snapshots allow:
- recovery
- audit
- branching
- time-travel debugging

Snapshots are not memory.
They are anchors.

---

## Drift

Drift is accumulated deviation over time.

Drift is:
- expected
- observable
- measurable

Drift is not failure.
Unobserved drift is failure.

LTP tracks drift without trying to eliminate it.

---

## Trajectory

A trajectory is an ordered sequence of transitions.

It represents:
- how the system arrived here
- not what the system decided

Multiple trajectories may coexist.
Only admissible ones may continue.

---

## Branch

A branch is a potential future trajectory.

Branches:
- are evaluated before execution
- may be accepted, deferred, or rejected
- do not imply choice

Branching does not mean prediction.
It means permission space.

---

## Execution

Execution is anything that changes the external world.

Examples:
- model inference
- API calls
- database writes
- human actions

Execution never happens inside LTP.
LTP only guards whether execution is allowed.

---

## Failure (LTP sense)

Failure is a local breakdown that preserves orientation.

Examples:
- incorrect output
- timeout
- retry
- crash

Failure becomes critical only if orientation is lost.

---

## Discontinuity

Discontinuity is loss of explainable continuity.

This includes:
- silent state mutation
- irreversible transitions without snapshot
- hidden decisions inside protocol logic

Discontinuity is the only true failure in LTP.

---

## Model-Agnostic

Model-agnostic means:
- models may change
- providers may change
- architectures may change

Orientation must not.

---

## Control Plane vs Data Plane

Data Plane:
- execution
- inference
- actions

Control Plane (LTP):
- orientation
- admissibility
- continuity

They must remain separate.

---

## Canonical Rule

If a system cannot answer:
“How did we get here?”
without guessing,

then continuity is already broken.

---

## Closing note

This glossary is normative.
If an implementation contradicts these definitions,
the implementation is wrong — not the glossary.