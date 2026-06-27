# AI Workflows

This folder is the canonical source of instructions for AI agents working with this Obsidian vault. It is intended to work across Codex, GitHub Copilot, ChatGPT, and other tools.

Vault root:

```text
C:\Users\tomko\Documents\GSD_Obsidian
```

Current top-level structure:

```text
GSD_Obsidian/
  AI_Workflows/        Agent-readable workflow instructions
  GSD/                 Personal action system and operational notes
  LLM Wiki/            Reference notes and interconnected wiki material
```

## Which Workflow To Use

Use `Email_Triage.md` when processing Gmail or other inbox material into actions, waiting-for items, projects, areas, or archive decisions.

Use `LLM Wiki.md` when processing durable reference material into the wiki: articles, PDFs, web pages, documentation, essays, research, useful email content, or notes that should become reusable knowledge.


Use `Gmail_Labeling.md` when applying Gmail labels or archiving messages.

Use `Agent_Handoff_Template.md` when starting a new AI session.

## Core Rules

- Treat these files as source of truth unless the user gives newer instructions in the current session.
- Keep GSD operational material separate from LLM Wiki reference material.
- Prefer small, precise edits over broad rewrites.
- Preserve existing wording and structure unless changing it is clearly part of the task.
- Never delete emails unless the user explicitly asks for deletion in the current session.
- If unsure whether something belongs in `GSD/` or `LLM Wiki/`, put task-like material in `GSD/` and durable reference material in `LLM Wiki/`.
