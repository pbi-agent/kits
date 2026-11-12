## Coding kit

- Workflow: `/refine-task` to clarify a request, `/plan` or `/plan-interactive` to design it, `/execute` to implement, `/review` then `/fix-review` until no findings remain, `/commit` to record the result.
- Use `/code-quality-review` for structural maintainability concerns that `/review` does not cover.
- Use `/orchestrate` when work splits into independent tasks. Delegate exploration to `explorer`, planning to `planner`, implementation to `worker`, and review to `code-reviewer`; the main agent owns the final quality.
- Do not commit, push, or open pull requests unless asked.
