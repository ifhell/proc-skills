---
name: handoff
description: Compact the current conversation into a handoff document for another agent to pick up. Also covers the surrounding context discipline - the context hierarchy, what to cut first and what to protect (context budget), and restartable session boundaries - when agent output degrades mid-session or you are switching between tasks.
argument-hint: "What will the next session be used for?"
disable-model-invocation: true
---

Write a handoff document summarising the current conversation so a fresh agent can continue the work. Save to the temporary directory of the user's OS (`$TMPDIR`, else `/tmp`; `%TEMP%` on Windows) - not the current workspace.

Include a "suggested skills" section in the document, naming which skills the next agent should call the Skill tool for.

Do not duplicate content already captured in other artifacts (specs, plans, ADRs, issues, commits, diffs). Reference them by path or URL instead.

Redact any sensitive information, such as API keys, passwords, or personally identifiable information.

If the user passed arguments, treat them as a description of what the next session will focus on and tailor the doc accordingly.

For the discipline around the handoff itself - the five-level context hierarchy, context packing, budget management (what to cut first, what to protect, compress before dropping, order for recency), restartable session boundaries, and confusion management - see [`context-engineering.md`](context-engineering.md).
