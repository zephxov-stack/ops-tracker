# ops-tracker — Agentic Layer

## v1 status
**No agentic actions in v1.** All actions are direct user-initiated CRUD.

## Future draftable actions (low risk — auto)
- Auto-tag priority from task title keywords.
- Draft a follow-up suggestion based on task age + status.
- Summarize a task's follow-ups into a note.
Storage: `value` + `source` + `confidence` + `review_status` on any AI-generated field.

## Future executable-after-approval (medium risk — light approval)
- Change task status to completed when all follow-ups done.
- Reassign a stalled task (user confirms).

## Human-only (high/critical risk)
- Delete a task or booking — human only.
- Cancel a lesson booking — human only (customer-facing impact).

## Named tools (future)
- `set_task_status` — update tasks.status.
- `create_followup` — insert follow_ups row.
- `summarize_task` — read task + follow-ups, return text.
No raw run_any/send_any tools.

## Audit log fields (future)
`id, user_id, action, target_table, target_id, before jsonb, after jsonb, created_at`.
Every agent-initiated change logs before/after.

## v1 vs later
v1: zero agent actions. Later: low-risk auto-tagging first, then medium-risk with approval, then audit-logged changes.
