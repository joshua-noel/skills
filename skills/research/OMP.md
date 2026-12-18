## In OMP

- The background agent is one `task` call. Use your own research agent if one is installed, else the default `task` agent. Do not `wait` for it: its result arrives by itself.
- The agent starts with no conversation and without your `AGENTS.md`, so its assignment holds the whole question, what the answer will be used for, and the file path to write.
- Several independent questions go in one `task` call, one item each, so they run side by side.
