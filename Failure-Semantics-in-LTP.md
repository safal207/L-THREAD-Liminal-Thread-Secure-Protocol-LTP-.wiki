# Failure Semantics in LTP  
### How errors, drift, and recovery are handled without breaking continuity

## Why this page exists

Most systems treat failure as an exceptional event.  
LTP treats failure as a normal condition in time.

This page defines how LTP understands failure, what it allows, and what it refuses to tolerate.

The goal is not to eliminate errors.  
The goal is to prevent loss of orientation.

---

## Core distinction

Errors are local.  
Loss of orientation is global.

LTP is designed to tolerate errors  
but never tolerate discontinuity.

---

## What counts as an error (allowed)

The following conditions are considered normal, local failures in LTP-compatible systems:

- Model hallucination  
- Incorrect output or action  
- Timeout or retry  
- Process restart  
- Node crash  
- Network partition  
- Model swap or version change  

These events may degrade results,  
but they do not invalidate the continuity of the system.

LTP expects them to happen.

---

## What counts as loss of orientation (not allowed)

The following conditions violate the LTP core invariant:

- Silent mutation of orientation state  
- Transition without admissibility check  
- Irreversible state change without snapshot  
- Mixing decisions into protocol logic  
- Loss of trajectory identity  
- Inability to replay or explain a transition  

Once orientation is lost, recovery is no longer deterministic.

At that point, the system is no longer LTP-compatible.

---

## How LTP localizes failure

LTP enforces failure locality through:

- Orientation snapshots (frozen, replayable)  
- Explicit transition boundaries  
- Admissibility checks before execution  
- Separation between validation and execution  

This ensures that failures:

- do not propagate silently  
- do not corrupt unrelated trajectories  
- do not require global reset  

---

## Recovery model

In LTP, recovery is not rollback-only.

Depending on context, recovery may be:

- Resume from last admissible snapshot  
- Re-evaluate admissibility with new constraints  
- Fork a new admissible branch  
- Defer execution until conditions stabilize  

What matters is not what failed,  
but whether continuity remains explainable.

---

## Why retries are safe in LTP

Retries are dangerous in most systems because they:

- repeat actions without context  
- amplify errors  
- obscure causality  

In LTP, retries are safe because:

- orientation is preserved  
- transitions are validated again  
- drift is accumulated, not erased  

A retry is a new transition, not a blind repeat.

---

## Relationship to observability

LTP turns failures into observable events, not anomalies.

Every failure can be inspected as:

- where orientation was before  
- what transition was attempted  
- why it was blocked or allowed  
- what changed afterward  

This makes failures auditable instead of mysterious.

---

## What LTP deliberately does not do

LTP does not:

- auto-correct errors  
- optimize recovery strategies  
- choose the “best” path  
- hide failures  

Those responsibilities belong to higher layers.

---

## Mental model

Think of LTP failure semantics as:

- guardrails, not airbags  
- fault containment, not fault avoidance  
- continuity witness, not execution supervisor  

---

## Summary

LTP assumes systems will fail.  
It refuses to let them forget who they are when they do.

Failures are acceptable.  
Discontinuity is not.