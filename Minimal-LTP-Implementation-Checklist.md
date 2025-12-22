# Minimal LTP Implementation Checklist  
### What must exist for a system to be LTP-compatible

This page defines the minimum required elements
for a system to claim LTP compatibility.

This is not about features.
This is about invariants.

If any item below is missing or violated,
the system is not LTP-compliant.

---

## 1. Orientation Snapshot

The system MUST define an explicit orientation snapshot.

The snapshot MUST be:
- immutable once created
- uniquely identifiable
- replayable

It MUST contain, at minimum:
- constraints
- admissible transitions
- temporal linkage to a previous snapshot (except genesis)

There is no such thing as an implicit orientation.

---

## 2. Explicit Transition Requests

All state changes MUST be expressed as transition requests.

A transition request MUST:
- reference a specific snapshot
- describe a proposed change
- be evaluated before execution

Direct mutation without a transition request is forbidden.

---

## 3. Admissibility Gate

Before any execution, the system MUST perform
an admissibility check.

The admissibility check MAY ONLY answer:
- allowed
- deferred
- rejected

It MUST NOT:
- choose between alternatives
- score outcomes
- optimize behavior

Admissibility is binary logic with temporal context.

---

## 4. Snapshot Before Execution

If a transition is admissible,
a new snapshot MUST be created
before execution begins.

Execution MUST NEVER occur first.

This guarantees:
- deterministic replay
- safe recovery
- explainable failures

---

## 5. Execution Outside the Protocol

All execution MUST live outside LTP.

This includes:
- model inference
- API calls
- database writes
- human actions

LTP may observe execution status,
but MUST NOT influence how execution happens.

---

## 6. Localized Failure Handling

Failures MUST be local.

A failure:
- MUST NOT corrupt orientation
- MUST NOT invalidate previous snapshots
- MAY affect future admissibility

Global resets indicate a broken implementation.

---

## 7. Deterministic Recovery

On restart or retry:
- the latest snapshot MUST be loaded
- admissibility MUST be recomputed
- no hidden state may exist

If recovery requires guessing,
the system is not LTP-compatible.

---

## 8. No Embedded Decisions

The protocol layer MUST NOT contain:
- goals
- preferences
- rewards
- utility functions
- rankings

If decisions appear in LTP code,
the boundary has been violated.

---

## 9. Separation of Concerns

A valid implementation MUST allow:
- removing LTP without changing decisions
- replacing models without breaking continuity
- changing policies without invalidating history

If LTP becomes indispensable for “what to do”,
it is no longer a protocol.

---

## 10. Conformance Visibility

The system SHOULD expose:
- snapshot structure
- transition traces
- admissibility outcomes

This may be via:
- logs
- inspectors
- audit tools

Opacity breaks trust.

---

## Final Check

Ask these questions:

- Can I replay system behavior without re-running execution?
- Are failures explainable without referencing goals?
- Does orientation survive restarts and retries?
- Does LTP ever “decide” anything?

If all answers are “yes”,
the implementation is aligned.

---

## Closing note

LTP compliance is not about complexity.
It is about restraint.

Most systems fail by doing too much.
LTP survives by refusing to.