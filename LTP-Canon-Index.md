# LTP Canon Index

This index defines the **canonical, frozen knowledge** of the Liminal Thread Protocol (LTP).

Canonical documents describe **invariants, boundaries, and guarantees** —
not implementations, products, or optimizations.

---

## 🔒 Core Canon (Frozen)

These documents define what **MUST remain stable** for LTP to be considered compliant.

- **Core Invariants**
  - Continuity
  - Admissibility
  - Determinism & Replay
  - Explicit Orientation

- **LTP Core Conformance Checklist**
  - Testable requirements for any LTP Core implementation

- **Non-Goals as Design Constraints**
  - What LTP explicitly does *not* do (planning, decision-making, optimization)

---

## 🛡️ Safety & Threat Model

Documents describing what LTP **prevents by design**, not by heuristics.

- **Threat Model & Impossible Attack Classes**
  - Classes of attacks that cannot succeed if LTP invariants are respected

- **Misuse Patterns**
  - Common architectural mistakes when integrating LTP

- **Operational Safety Rules**
  - “LTP must never directly cause actions or decisions”

---

## 🧭 Scope & Positioning

Defines **where the protocol ends** and where higher layers begin.

- **Continuity & Admissibility Focus**
  - LTP validates transitions, not outcomes

- **Meaning as Permission**
  - Meaning authorizes state change; it does not command execution

---

## 🧪 Conformance & Inspection

How implementations are verified.

- **Conformance Specification**
- **Inspection & Trace Analysis**
  - Deterministic replay
  - Drift visibility
  - Transition auditability

---

## 📌 Canonical Rule of Thumb

> **If LTP output can directly cause an action — the system is already broken.**  
> **If removing LTP changes decisions — logic was embedded where it does not belong.**

---

## 🧾 Canon Policy

- Canon texts evolve slowly.
- Changes require explicit justification.
- Canon describes **what must be true**, not **how to build it**.