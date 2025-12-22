# LTP Lifecycle  
### From first snapshot to long-running systems

This page describes the lifecycle of an LTP-compatible system.
It shows how orientation is created, preserved, and evolved over time.

This is not an implementation guide.
This is a behavioral contract.

---

## 1. Initialization

Every LTP system begins with an initial orientation snapshot.

This snapshot defines:
- initial constraints
- initial admissible transitions
- temporal identity of the system

There is no “empty” state.
If no orientation exists, the system is not yet alive.

---

## 2. Event Arrival

An event is any external stimulus:
- user input
- system signal
- retry
- restart
- scheduled trigger

Events do not directly cause execution.
They request a transition.

---

## 3. Transition Request

Each event produces a transition request.

A transition request includes:
- current orientation snapshot
- proposed change
- execution intent (optional)

At this stage:
- nothing has happened yet
- no side effects exist

---

## 4. Admissibility Check

LTP evaluates the transition.

It answers only:
- does this preserve continuity?
- does it respect constraints?
- is execution permitted now?

No ranking.
No optimization.
No decision-making.

Result:
- admissible
- deferred
- rejected

---

## 5. Snapshot Freeze

If admissible, a new orientation snapshot is created.

This snapshot:
- becomes immutable
- is linked to its predecessor
- records drift and constraints

This happens before execution.

---

## 6. Execution (Outside LTP)

Execution happens outside the protocol.

Examples:
- model inference
- API calls
- database writes
- human actions

LTP does not observe *results*.
It only observes *whether execution occurred*.

---

## 7. Outcome Observation

After execution, the system may report:
- success
- failure
- partial completion
- timeout

These outcomes:
- do not retroactively change orientation
- may influence future admissibility

Failures are local.
Orientation remains intact.

---

## 8. Drift Accumulation

Over time, drift accumulates.

Drift may come from:
- retries
- degraded outputs
- delayed execution
- partial failures

Drift is tracked, not corrected.

Correction is a decision — not a protocol concern.

---

## 9. Branching (Optional)

At any snapshot, multiple future branches may exist.

Branches represent:
- different admissible continuations
- not competing predictions

Only one branch is typically executed.
Others remain as explainable alternatives.

---

## 10. Recovery and Replay

If a system crashes or restarts:
- the latest orientation snapshot is loaded
- admissible transitions are recomputed

No guessing.
No re-learning.
No hidden state.

Recovery is deterministic.

---

## 11. Long-Running Continuity

In long-running systems:
- models may change
- agents may change
- policies may change
- humans may intervene

Orientation must not.

If orientation survives, the system remains the same system.

---

## Canonical Invariant

Execution may fail.
Outputs may be wrong.
Models may hallucinate.

Orientation must remain explainable.

---

## Closing statement

LTP does not accelerate systems.
It stabilizes them.

Time is the hardest problem.
This lifecycle exists to survive it.