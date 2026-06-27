# Email Triage Workflow

Use this workflow for Gmail inbox processing and other message triage that may produce tasks, waiting-for items, area notes, project notes, wiki notes, or archive decisions.

## Purpose

The goal is to leave the inbox clearer while making future action as easy as possible. Capture only real next actions in `GSD/Actions.md`; store useful context in the relevant area, project, or wiki note; then label and archive processed email according to `Gmail_Labeling.md`.

## Target Folder

Operational notes live under:

```text
GSD/
```

Typical files include:

```text
GSD/Actions.md
GSD/Waiting.md
GSD/Areas/Home.md
GSD/Areas/Family.md
GSD/Areas/Health.md
GSD/Areas/Work.md
GSD/Projects/MagicMirror.md
```

If the vault structure has changed, inspect `GSD/` to determine the closest match and ask the user for confirmation when the correct target is unclear.

## Triage Buckets

For each email or thread, decide whether it contains:

- A concrete next action.
- A waiting-for item.
- Project or area context worth preserving.
- Durable reference material for `LLM Wiki/`.
- No action and no durable note.

## Default Capture Approach

Use this default hierarchy:

1. Put true next actions in `GSD/Actions.md`.
2. Put delegated follow-ups in `GSD/Waiting.md`.
3. Put useful life/admin context in the relevant `GSD/Areas/` or `GSD/Projects/` note.
4. Put durable reference material in `LLM Wiki/` using `Wiki_Ingestion.md`.
5. Treat receipts, policy updates, marketing, routine confirmations, and FYI notices as no-action unless they clearly imply a decision, risk, or follow-up.

Do not create broad monthly catch-all actions such as:

```markdown
- [ ] Confirm February account/subscription/security changes were expected or resolved
```

These are hard to complete because they force the user to re-triage the month. Split out the real decisions or risks, and demote the rest to notes or no-action.

## Actions

Add actions only when there is a real next step. Write them as checkboxes in `GSD/Actions.md` under the most appropriate heading.

A good action should be completable without researching an entire mailbox batch. It should include the specific account, person, service, amount, date, deadline, or decision wherever known.

Preferred style:

```markdown
- [ ] Decide whether to cancel Disney+ after the February 2025 price increase #admin #subscriptions
  - Source: Gmail, Karen forwarded Disney+ subscription update, 2025-02-17.
```

Another good style:

```markdown
- [ ] Confirm Facebook login near Bracknell on 2025-12-04 was expected #admin #security
  - Source: Gmail, Facebook security alert, 2025-12-04.
```

Avoid vague actions like `Look into this`, `Review account changes`, or `Confirm monthly admin was resolved` unless there is a short checklist underneath that makes the action concrete.

## When To Split Vs Note

Split into separate actions when items require different decisions or different places to check.

Examples:

```markdown
- [ ] Decide whether Disney+ should stay cancelled/active after the February 2025 price increase #admin #subscriptions
- [ ] Confirm PayPal new-device login on 2025-01-08 was expected #admin #security
```

Use an area/project note instead when the email is useful context but does not need action.

Example:

```markdown
- 2025-02: Finance/admin notices received from HSBC, AO Finance, NatWest, Virgin Money, Santander, and PayPal; no direct action identified during triage.
```

Use no-action when the message is routine and adds no useful future context.

## Waiting For

Use `GSD/Waiting.md` when responsibility has moved to someone else and a follow-up may be needed.

Preferred style:

```markdown
- [ ] Waiting for Royal Berkshire appointment letter for Karen ENT referral
  - Source: Gmail, Binfield Surgery, 2026-06-14.
```

## Area And Project Notes

Use area files for useful life context that does not require a task.

Examples:

```markdown
- 2026-06-14: Binfield Surgery changed Karen ENT referral to Royal Berkshire.
- 2026-06-18: Sky sent subscription price-change notice.
```

Use project files when the email directly relates to a named project, for example `GSD/Projects/MagicMirror.md`.

## Reference Material

If an email contains durable knowledge rather than operational admin, process it with `Wiki_Ingestion.md` and place the result under `LLM Wiki/`. If it also creates an action, capture the action in `GSD/Actions.md` and the reference note in `LLM Wiki/`.

## Approval

Default behavior depends on the user request:

- If the user asks for a proposed triage batch, summarize proposed Obsidian updates, no-action items, and Gmail actions before changing Gmail.
- If the user explicitly says no separate approval is needed, proceed with Obsidian updates and Gmail actions.
- If the instruction is ambiguous, ask before applying Gmail labels or archiving.

## Completion Criteria

A triage batch is complete when:

- Concrete actions have been added to `GSD/Actions.md`.
- Waiting-for items have been added to `GSD/Waiting.md`.
- Useful area/project notes have been added under `GSD/Areas/` or `GSD/Projects/`.
- Durable reference material has been added under `LLM Wiki/` when appropriate.
- Gmail labels/archive have been applied according to `Gmail_Labeling.md`.
- No emails have been deleted.
