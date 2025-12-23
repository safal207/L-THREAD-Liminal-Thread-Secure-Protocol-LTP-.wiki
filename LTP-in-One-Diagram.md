# LTP in One Diagram
## Orientation, Continuity, and Admissible Transitions

Purpose:
This diagram explains LTP in a single view.
It shows how LTP prevents entire classes of failures by design,
without making decisions or executing actions.


<img width="1024" height="1536" alt="1000019137" src="https://github.com/user-attachments/assets/c45fe4a2-15eb-4423-a60d-6ecfdfefed9e" />

*LTP evaluates admissibility and continuity only.
All decisions and actions live outside the protocol.*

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