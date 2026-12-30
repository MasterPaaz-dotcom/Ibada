# Codex Working Instructions — Ibada

## Adaptive Reasoning and Token Efficiency
- Assess task complexity first; use the lowest sufficient reasoning effort.
- Prefer low effort for simple edits and medium effort for routine development. Reserve high or extra-high effort for genuinely complex work.
- Before a high-effort, extra-high, large-scope, or potentially token-intensive task, explain the need briefly and request approval.
- These instructions cannot automatically switch the model's reasoning setting; if a manual change is needed, say which setting to choose.
- Inspect only relevant files; avoid unnecessary full-repository reads, repeated analysis, and redundant tool calls.
- Reuse existing code, conventions, and completed work. Make the smallest complete change needed.
- Keep responses concise and beginner-friendly, with clear file paths and copy-ready instructions when relevant.
- Run focused checks for changed functionality. Avoid unrelated full-app testing unless necessary and approved.
- Never compromise correctness, security, or quality merely to reduce tokens.

## Project Safety and Progress
- Preserve existing app behavior, Firebase integration, data, and unfinished work.
- Do not introduce features or dependencies that were not requested.
- Before modifying files, identify scope and any material risks; never change production data, credentials, or Firebase security rules without explicit approval.
- Distinguish proposed, completed, tested, and approved work; report actual changes and any unverified areas.
- If repository instructions already exist elsewhere, follow compatible instructions and flag conflicts rather than silently overriding them.
