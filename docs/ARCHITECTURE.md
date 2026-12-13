# ops-tracker — Architecture

## Stack
Next.js (App Router) · Supabase (Postgres + RLS) · Vercel deploy.

## Build now vs later
**Now:** tasks, members, lesson bookings, follow-ups, dashboard with filters.
**Later:** notifications, recurring tasks, CSV export, AI task summaries.

## Key user action flow
1. User clicks "+ New Task" on dashboard.
2. Form opens (title, assignee, due date, priority, stage, notes).
3. Submit → server action writes to `tasks` via `lib/data/tasks.ts`.
4. Dashboard revalidates; new task appears in "open tasks".
5. User opens task → detail panel → clicks "Mark completed" → status updates → dashboard reflects it.

## Responsive nav shell
Left sidebar on desktop (Dashboard · Tasks · Bookings · Members); collapses to hamburger on mobile. Current section highlighted.

## Layer plan
1. **Data layer** (`lib/data/`) — all Supabase reads/writes; UI never calls Supabase directly.
2. **App logic** — server actions for create/update/delete.
3. **Smart features** (`lib/ai/`) — none in v1; stub for later summaries.

Core runs fully without AI — it's pure CRUD + filtering on Postgres.

## Repo structure
```
app/            # routes: dashboard, tasks, bookings, members
components/      # UI components per feature
lib/data/        # tasks.ts, members.ts, bookings.ts, followups.ts
lib/actions/     # server actions
lib/ai/          # (empty in v1)
lib/db.ts        # supabase client
tests/           # beside features
```

## Module map
| Module | Responsibility | Data owned | Build order |
|--------|---------------|------------|-------------|
| members | manage team members | members | 1 |
| tasks | create/update/status tasks + follow-ups | tasks, follow_ups | 2 |
| bookings | schedule lesson bookings | lesson_bookings | 3 |
| dashboard | surface overdue/due-soon/completed | reads across all | 4 |
