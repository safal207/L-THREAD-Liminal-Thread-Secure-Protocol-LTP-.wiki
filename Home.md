Welcome to the L-THREAD-Liminal-Thread-Secure-Protocol-LTP- wiki!


# LTP Canon

Welcome to the canonical documentation of the
**Liminal Thread Protocol (LTP)**.

This wiki defines the **non-negotiable core** of LTP:
what it is, what it guarantees, and what it must never become.

LTP is not a framework, not an agent system, and not a decision engine.
It is a **continuity and admissibility protocol** designed to preserve
orientation across time, retries, failures, and restarts.

---

## What LTP Does (in one sentence)

**LTP does not decide what should happen.
It ensures that whatever happens remains coherent over time.**

---

## Start Here

If you read only one page, read this:

- **[LTP in One Diagram]**  
  A single visual model explaining orientation, continuity,
  and admissible transitions — without decisions or actions.
 <img width="1024" height="1536" alt="529556349-c45fe4a2-15eb-4423-a60d-6ecfdfefed9e" src="https://github.com/user-attachments/assets/18dd5c9f-05a6-41da-b8f7-f98f7d68903d" />

---

## Canonical Concepts

These pages define the frozen core of the protocol:

- **Orientation** — how systems know where they are
- **Continuity** — how identity survives time and failure
- **Admissibility** — what transitions are allowed to exist

---

## Safety and Non-Goals

LTP is defined as much by its limits as by its capabilities:

- **[What LTP Is Not]**
- **[LTP Limits and Non-Goals]**
- **[Threat Model & Impossible Attack Classes (by Design)]**

These constraints are intentional and permanent.

---

## Conformance and Implementation

For builders and auditors:

- **LTP Core Conformance Checklist**
- **Allowed Failure Modes**
- **Misuse Patterns**
- **Operational Notes**

Any implementation claiming LTP compatibility
must satisfy these invariants.

---

## Rule of Thumb

If LTP output can directly cause an action,
the system is already broken.

If removing LTP changes decisions,
logic was embedded where it does not belong.

---

LTP is intentionally minimal.
Its power comes from restraint.

Everything meaningful grows **on top of the protocol —
never inside it**.