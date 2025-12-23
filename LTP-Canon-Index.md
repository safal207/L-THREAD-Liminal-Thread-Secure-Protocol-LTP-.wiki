# LTP Canon Index

Status: CANONICAL / FROZEN (v1.0-ready)

This page defines the authoritative map of the Liminal Thread Protocol (LTP) specification space.

Canonical texts describe invariants, guarantees, and non-negotiable constraints of the protocol.
They are not subject to reactive changes, feature pressure, or implementation convenience.

If an implementation conflicts with the Canon, the implementation is wrong.

---

## What This Index Is

This index exists to provide a stable orientation surface for everyone interacting with LTP:

- Protocol implementers
- System architects
- Auditors and reviewers
- Security researchers
- Downstream product teams

It defines what LTP is, what it is not, and what must never change.

---

## Core Canon (Frozen)

These documents define the irreducible core of LTP.
Any system claiming LTP Core compliance MUST conform to these invariants.

### Orientation & Continuity
Defines how continuity is preserved across time, retries, failures, and model changes.
Orientation describes where the system is in its trajectory, not what it should do next.

- Orientation is explicit
- Orientation is replayable
- Orientation is preserved across retries and restarts

### Admissibility & Constraints
Defines how transitions are evaluated for permissibility without embedding decision logic.

- LTP evaluates transitions, not outcomes
- LTP validates coherence, not utility
- LTP may block or defer, but never decide

### Limits & Non-Goals
Explicit declaration of what LTP does not attempt to solve.

- No decision-making
- No optimization
- No planning
- No orchestration
- No business logic

Defining limits is a feature, not a weakness.

---

## Safety Canon

These documents define why entire classes of failures are impossible by design.

### Threat Model & Impossible Attack Classes
Describes which attack classes are structurally prevented by LTP’s architecture.

Examples:
- Prompt injection
- Instruction smuggling
- Memory poisoning
- Silent context drift
- Execution via untrusted text

If an attack requires text to directly cause action, it is incompatible with LTP by design.

### Misuse Patterns
Describes common integration mistakes that break LTP guarantees.

Examples:
- Treating LTP output as executable intent
- Embedding goals inside the protocol
- Allowing LTP to mutate domain state
- Letting infrastructure “help” with decisions

These patterns are forbidden.

---

## Operational Canon

These documents describe how LTP behaves under real-world conditions.

### Allowed Failure Modes
Defines failures that are acceptable and expected.

- Local failure
- Deferred execution
- Replayable interruption
- Explicit rejection

Global failure is never acceptable.

### Drift & Recovery
Defines how orientation drift is detected, surfaced, and handled.

- Drift is observable
- Drift is reportable
- Drift is never silent

Recovery must preserve identity of trajectory.

---

## Conformance Canon

These documents define how compliance is evaluated.

### LTP Core Conformance Checklist
Defines the minimum required invariants for claiming LTP Core compatibility.

Required:
- Explicit orientation
- Deterministic replay
- Separation of transition and execution
- Drift visibility
- Constraint evaluation without decision logic

Non-required:
- Specific models
- Specific languages
- Specific runtimes
- Specific UIs

---

## RFC & Evolution Process

Canonical documents do not evolve casually.

- Any change to the Canon requires an RFC
- RFCs must justify why an invariant must change
- Backward compatibility must be explicitly addressed

The default answer to Canon changes is “no”.

---

## Rule of Thumb (Final Anchor)

If LTP output can directly cause an action — the system is already broken.

If removing LTP changes decisions — logic was embedded where it does not belong.

---

## Closing Statement

LTP is intentionally minimal.

Its power does not come from intelligence,
but from restraint.

Everything meaningful grows on top —
not inside.