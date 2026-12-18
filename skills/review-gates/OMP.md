## In OMP

- A fresh reviewer is a `task` call to the bundled `reviewer` agent. It starts with no conversation, so the fresh context is real.
- Its assignment holds what it may look at (the diff range or head SHA, or the document path) and the questions from this skill, never your opinion.
- For a narrow re-check, start a new `reviewer` and give it the new commits and the earlier findings.
- A subagent gets `RULES.md` but not `AGENTS.md`: put any review rule it must follow in the assignment.
