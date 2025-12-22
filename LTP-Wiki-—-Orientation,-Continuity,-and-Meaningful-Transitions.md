# LTP Wiki — Orientation, Continuity, and Meaningful Transitions

Welcome to the L-THREAD (Liminal Thread Protocol) Wiki.

This wiki exists to explain LTP in human terms —  
its motivation, mental models, and design rationale —  
without redefining or modifying the protocol itself.

## What this Wiki is

- A human-readable guide to understanding LTP
- Explanations of *why* the protocol exists, not just *how*
- Conceptual models: orientation, continuity, drift, frozen snapshots
- Context for decisions already fixed in the canonical specification

## What this Wiki is NOT

- Not a source of truth
- Not a protocol specification
- Not a place for normative definitions

All canonical and binding definitions live in:
- `/docs/canon`
- RFC documents
- Protocol schemas and conformance tests

If something in this Wiki conflicts with the canon —  
the canon always wins.

## How to read this Wiki

If you are new to LTP:
- Start with **What problem LTP solves**
- Then **Orientation vs Prediction**
- Then **Why stateless protocols fail over time**

If you are building on LTP:
- Read **Building on LTP without violating the core**
- Then **Limits and non-goals**
- Then **Common misconceptions**

If you are researching or designing systems:
- **Frozen orientation snapshots**
- **Replay, audit, and continuity**
- **Temporal permission and deferred execution**

## Core idea (in one sentence)

LTP does not predict the future.  
It preserves the path through it.

Errors are local.  
Loss of orientation is not.