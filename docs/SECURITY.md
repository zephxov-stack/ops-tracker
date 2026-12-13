# ops-tracker — Security

## Secret handling
Supabase URL + anon key: public, safe in frontend. Service role key: server-only, never in client code, stored in Vercel env vars. No secrets in repo.

## Permission model
- **v1 (demo):** permissive RLS — all reads/writes open so app renders without login. No auth wall.
- **Lock-down sprint:** enable auth; replace policies with `auth.uid() = user_id` on tasks, lesson_bookings, members. Anonymous access removed. Each user sees only their own data.
- Agent (future) inherits the logged-in user's permissions — can't read/write rows the user can't.

## Approved-tools rule
Any future agent uses named, allow-listed tools only (e.g. `set_task_status`, `create_followup`). No raw SQL execution, no arbitrary API calls, no send_any.

## Audit principle
Every meaningful action (create/update/delete) is traceable to a user_id. Future agent actions log before/after to audit_logs. If a feature can't be audited, don't ship it.

## Honesty
If RLS policies or auth edge cases exceed the builder's certainty, stop and get a human review before enabling lock-down. Never claim "secure" before testing with real auth flows.
