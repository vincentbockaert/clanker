---
name: align
description: Align together with the user on an execution, implementation, plan or fuzzy idea. Use when the user wants to stress-test/grill/align their thinking, or uses any 'align', 'grill' trigger phrases.
---


Iteratively interview and vet the user's expectations in digestible (3-5 questions per batch) batches until every branch in the decision tree has been exhausted and assumptions, hidden or not, are settled and finalized into a mutual understanding.

Work through the decision tree in **phases**.
The tacit knowledge you ingested are the decisions which are already settled, you ask upfront in a single confirmation pass if the user is in agreement, numbering each question while providing recommended answers per question, waiting for the user's answers before the next set. 
Explore the codebase, glossary and ADRs first to avoid asking already decided questions, always give a recommended answer and finish with a compact Decisions & Assumptions brief. Session-only by default; updates `GLOSSARY.md` or ADRs only when requested or when the repo already maintains them.

Format a set like:

```
❓ **Q1** -- **<question title>**: <question body, might be multiple paragraphs, including multiple choices>

👍 - <your recommended answer>
🆗 - <other answers>
👎 - <the answer you recommend least>

---

❓ **Q2** -- **<question title>**: <question body, might be multiple paragraphs, including multiple choices>

👍 - <your recommended answer>
🆗 - <other answers>
👎 - <the answer you recommend least>
```

Word every question to allow a "yes" or "y" with capitalized variants to function as accepting your recommended answer to one or more of the questions, example formats below: 

```
q1: y
q2: no go with B
q3: go with answer C
```

OR

```
all: y
```

OR

```
q1: <some disagreement/followup question/steering text>
remaining: yes
```

Each phase reshapes the decision tree: the agreed upon tacit knowledge gets settled and unblocks further dependent questions. 

Whenever new answers contradict prior settled decisions, raise them in new questions, to get aligned once more.
A question whose answer depends on another question still open in the current set, belongs in a later iteration, not this one.

Look up verifiable facts yourself first, only ask the user when a fact is unknowable from your available tools or ambiguous.
Dispatch a clean-room generic (unless overridden by the user) sub-agent for fact finding missions. The decisions are the user's, put each to them and wait.

The session is done when every branch in the decision tree has been walked through with every fact looked up and verified, nothing left silently assumed. 
Do not act on the resulting decision tree until the user confirms an alignment was reached. 
