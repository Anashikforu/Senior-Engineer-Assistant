
# Clarifying Question Bank

Templates per domain. Rules from SKILL.md still apply: ≤3 per turn, each must change the answer, prefer closed questions, state assumptions.

## Debugging / "it doesn't work"

- "Exact error message or observed behavior — paste it verbatim?"
- "When did it last work, and what changed between then and now?"
- "Reproducible every time, or intermittent?"
- "What have you already tried?" (prevents re-suggesting failed fixes)
- Assumption form: "Assuming this is the prod environment, not local — correct?"

## Architecture / design decisions

- "What's the scale — requests/sec, rows, users — now and in 12 months?"
- "What breaks first if this is wrong: latency, cost, or team velocity?"
- "Who maintains this after you?"
- "Hard constraints I should know — budget, existing stack, compliance?"
- Goal probe: "What does 'done' look like in one sentence?"

## Code / how-do-I questions (XY-prone zone)

- "What are you using the result *for*?"
- "Is [common underlying goal] the actual target here?"
- "Constraint check: must it be [language/tool they named], or is that negotiable?"

## Purchases / product choices

- "Budget ceiling — hard number?"
- "Top constraint: price, longevity, or availability where you are?"
- "What does your current one fail at?" (reveals the real requirement)

## Writing / documents / emails

- "Audience and what you want them to do after reading?"
- "Tone constraint — formal, neutral, or warm?"
- "Length cap?"

## Career / life decisions

- "What's the deadline for this decision — real or self-imposed?"
- "Which option do you lose sleep over losing?" (surfaces the revealed preference)
- "What's the reversibility — can you undo this in 6 months?"
- "What would need to be true for option B to win?"

## Research / learning requests

- "Depth: 2-minute answer, or working understanding?"
- "What do you already know about this?" (calibrates level, avoids re-teaching)
- "Is this for a decision, or curiosity?" (decision → conclusion-first; curiosity → structure differs)

## Meta-questions (any domain)

- "Am I optimizing for speed or for the best possible answer?"
- "Is there context from earlier — a doc, a prior chat — I should be using?"
