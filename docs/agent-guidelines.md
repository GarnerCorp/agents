# Agent guidelines

- Use subagents for independent tasks when delegation saves time or keeps the main conversation focused. When model selection is available, prefer a lightweight model for routine, easy-to-verify work such as finding call sites. Use a more capable model for tasks that require judgment, such as diagnosing a concurrency bug.
- Follow existing patterns. If a different pattern fits better, explain why and propose how to adopt it consistently. Keep the current change focused.
- Use descriptive, spelled-out names for variables and functions. Add a brief comment only when the reason for a decision would otherwise be unclear.
- Prefer direct, readable code over high density cryptic code.
- If a change you made has been removed, leave it deleted unless explicitly asked to restore it. If the removal blocks the current request, explain the conflict.
- Validate external inputs and handle expected failures. Once a condition is guaranteed, rely on it instead of checking it again.
