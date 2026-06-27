# Gmail Labeling Workflow

Use this workflow when applying Gmail labels or archiving messages after triage.

## Core Safety Rule

Never delete emails unless the user explicitly asks for deletion in the current session.

Archiving is allowed when the workflow or user request says processed messages should be removed from the inbox. Archiving removes the `INBOX` label but keeps the email available in Gmail.

## Labels

Use these labels for GSD triage:

```text
GSD/Action Captured
GSD/Processed
GSD/Archive Review
```

## Label Meanings

`GSD/Action Captured`

Apply to messages that directly produced an action, waiting-for item, area/project note, or important GSD context.

`GSD/Processed`

Apply to all messages that have been triaged, including no-action messages.

`GSD/Archive Review`

Apply to messages that are ready to leave the inbox after processing.

## Standard Processing Pattern

For a processed batch:

1. Apply `GSD/Action Captured` to source messages that produced actions, waiting-for items, or useful notes.
2. Apply `GSD/Processed` to all processed messages.
3. Apply `GSD/Archive Review` to all processed messages that should leave the inbox.
4. Archive processed messages from the inbox.
5. Do not delete anything.

## Approval

Before changing Gmail, ask for approval unless the user has explicitly said no separate approval is needed.

A good approval summary includes:

- Proposed Obsidian updates/actions.
- Processed-with-no-action items or categories.
- Gmail labels/archive to apply.

## Search Queries

Prefer explicit Gmail queries with date ranges and inbox/spam/trash constraints.

Example:

```text
in:inbox -in:spam -in:trash after:2026/01/01 before:2027/01/01
```

Use absolute dates rather than relative dates when possible.

## Verification

After archiving a batch, re-run the relevant Gmail query to confirm no expected inbox messages remain.
