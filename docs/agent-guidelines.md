# Agent guidelines

- Use subagents where practical to break down problems, speed up responses, and preserve context windows.
- Follow existing patterns. If a new pattern fits better, highlight it and propose adopting it consistently everywhere in one change.
- Avoid comments. Use descriptive, spelled-out names for variables and functions so the code reads naturally.
- Prefer direct, readable code over high density cryptic code.
- If a change you made is gone when you receive the next prompt, leave it deleted unless explicitly asked to restore it. Do not treat its removal as drift to fix.
- Avoid overly defensive programming.
