# LTP in One Diagram
## Orientation, Continuity, and Admissible Transitions

Purpose:
This diagram explains LTP in a single view.
It shows how LTP prevents entire classes of failures by design,
without making decisions or executing actions.

---

┌──────────────────────────────────────────────────────────┐
│                    UNTRUSTED CONTEXT                      │
│                                                          │
│  Web Pages · External Text · Tools Output · Signals       │
│                                                          │
│  (Data, instructions, prompts, noise)                    │
│                                                          │
└───────────────┬──────────────────────────────────────────┘
                │
                │  ContextEvent (never executable)
                ▼
┌──────────────────────────────────────────────────────────┐
│                  CONTEXT INGESTION LAYER                 │
│                                                          │
│  - Parses input                                          │
│  - Classifies source                                     │
│  - Assigns trust level                                   │
│                                                          │
│  Output: Semantic Signals (not actions)                  │
│                                                          │
└───────────────┬──────────────────────────────────────────┘
                │
                ▼
┌──────────────────────────────────────────────────────────┐
│              LTP CORE (FROZEN / CANONICAL)               │
│                                                          │
│  This layer NEVER:                                       │
│  - decides                                               │
│  - optimizes                                             │
│  - executes                                              │
│                                                          │
│  This layer ONLY:                                        │
│  - preserves orientation                                 │
│  - checks continuity                                     │
│  - validates admissibility                               │
│                                                          │
│  ------------------------------------------------------  │
│                                                          │
│  Inputs:                                                 │
│  - Current Orientation Snapshot                          │
│  - Proposed Semantic Change                              │
│                                                          │
│  Evaluation:                                             │
│  - Is the transition coherent?                           │
│  - Does it preserve trajectory identity?                 │
│  - Does it violate constraints?                          │
│                                                          │
│  Output:                                                 │
│  - ProposedTransition                                    │
│  - BLOCKED | DEFERRED | ADMISSIBLE                        │
│                                                          │
└───────────────┬──────────────────────────────────────────┘
                │
                │  (No execution happens here)
                ▼
┌──────────────────────────────────────────────────────────┐
│                DECISION & ACTION LAYERS                  │
│               (OUTSIDE OF LTP BY DESIGN)                 │
│                                                          │
│  Possible components:                                    │
│  - Agents                                                │
│  - Models                                                │
│  - Policies                                              │
│  - Human approval                                        │
│                                                          │
│  Actions may occur ONLY if:                              │
│  - Transition is admissible                              │
│  - Authority exists                                      │
│  - Context allows                                        │
│                                                          │
│  LTP does not know WHAT is done or WHY                   │
│                                                          │
└──────────────────────────────────────────────────────────┘

---

Key Properties (Why This Works)

1. Text ≠ Instruction
Untrusted text never becomes an action.
It can only influence context evaluation.

2. Meaning ≠ Execution
Understanding something does not grant the right to act.

3. Transition ≠ Decision
LTP validates whether a change is allowed,
not whether it is desirable.

4. Memory Is Protected
Only verified transitions are recorded.
Untrusted instructions never poison memory.

5. Failures Are Local
Errors block or defer transitions.
They never silently corrupt state.

---

Rule of Thumb

If a piece of text can directly cause an action,
LTP is not being used correctly.

If removing LTP changes decisions,
logic was embedded where it does not belong.

---

Closing Line

LTP does not make systems smarter.
It makes them impossible to trick.