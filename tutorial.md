1. What is LTL?
Linear Temporal Logic (LTL) is a type of formal logic used to reason about how things change over time. Unlike classical logic which only reasons about what is true right now, LTL allows you to express statements like "this will eventually happen" or "this must always be true." It is widely used in AI, robotics, program verification, and autonomous systems to specify and check behaviors that unfold over a sequence of time steps.

2. Key Operators
LTL extends classical logic with four temporal operators:
OperatorSymbolMeaningExampleAlwaysGThe property holds at every future time stepG(safe) — the system is always safeEventuallyFThe property holds at some future time stepF(goal) — the robot eventually reaches the goalNextXThe property holds at the very next time stepX(green) — the light is green nextUntilUThe first property holds until the second becomes truealarm U disarmed — alarm stays on until disarmed

3. How to Write LTL Formulas — Step by Step
Step 1: Write your requirement in plain English.
"The door must always be locked when the alarm is off"
Step 2: Identify the key propositions (things that are true or false).
locked = the door is locked
alarm_off = the alarm is off
Step 3: Identify which temporal operator fits.
"always" → use G
Step 4: Write the formula.
G(alarm_off → locked)

4. Worked Examples
Example 1 — Robot Navigation:
"The robot will eventually reach the charging station"
F(at_charger)
Example 2 — Traffic Light:
"The light is always either red, yellow, or green"
G(red ∨ yellow ∨ green)
Example 3 — Safety System:
"The engine never turns on until the seatbelt is fastened"
¬engine U seatbelt
Example 4 — Multi-step Sequence:
"The system will eventually reach a ready state and stay ready forever"
F(G(ready))

5. How LLMs Translate Natural Language to LTL
Large language models can be prompted to convert plain English requirements into LTL formulas. For example:
Input to LLM:
Translate this to LTL: "The alarm will sound until the door is closed"
LLM Output:
alarm U door_closed
This is powerful because it allows non-experts to write formal specifications just by describing behavior in plain English, with the LLM handling the translation into precise logic.

6. Common Mistakes to Avoid

Confusing F and G: F means "at some point" — G means "at all points." "The system is eventually always safe" is F(G(safe)), not G(F(safe)).
Forgetting parentheses: Operator precedence matters. G(p → q) is very different from G(p) → q.
Using Until incorrectly: p U q requires p to be true at every step before q — not just sometimes.


7. Further Reading

LTL Introduction: https://people.eecs.berkeley.edu/~sseshia/fmee/lectures/TemporalLogicIntro.pdf
CMU LTL Paper: https://www.andrew.cmu.edu/user/runmingl/paper/ltl.pdf