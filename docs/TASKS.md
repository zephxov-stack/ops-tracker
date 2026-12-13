# ops-tracker — Sprints

## Sprint 1 — Core engine: tasks + members (DB-first, no login)
**Goal:** Create, assign, and complete a task end-to-end.
- [ ] Set up Supabase schema (members, tasks, follow_ups, lesson_bookings).
- [ ] Seed 4 members, 6 tasks (mixed statuses/dates), 2 bookings.
- [ ] `lib/data/` for members + tasks CRUD.
- [ ] Server actions: createTask, updateTaskStatus, updateTask.
- [ ] Task list page + new-task form + task detail panel.
- [ ] Mark completed flow.
- [ ] Empty/loading/error states.
**DoD:** User creates a task, assigns it, sets a due date, marks it completed — persisted to DB, UI reflects it. No login required.

## Sprint 2 — Dashboard + filters (v1 functional milestone)
**Goal:** See what's overdue, due soon, and completed at a glance.
- [ ] Dashboard route: overdue / due-soon / completed-this-week / all-open sections.
- [ ] Rule-based ranking (overdue→due-soon→open→completed).
- [ ] Filter by member + priority.
- [ ] Responsive sidebar nav (Dashboard · Tasks · Bookings · Members).
**DoD:** Success scenario usable — dashboard shows 3 overdue tasks in red, user completes one, it moves to completed section, under 30 seconds.

## Sprint 3 — Lesson bookings + follow-ups
**Goal:** Schedule lessons and track follow-ups.
- [ ] Bookings page: create/list/cancel lesson bookings.
- [ ] Follow-ups on task detail: add, mark done.
- [ ] Members page: add/edit member.
**DoD:** User schedules a lesson, adds a follow-up to a task, marks follow-up done.

## Sprint 4 — Lock it down (auth + RLS)
**Goal:** Per-user data isolation.
- [ ] Enable Supabase auth (email/password).
- [ ] Replace permissive RLS with `auth.uid() = user_id` policies.
- [ ] Signup/login pages.
- [ ] Stamp `user_id` on all new rows.
**DoD:** User A can't see user B's tasks. Anonymous access blocked. Get human review if RLS edge cases unclear.

## Sprint 5 — Polish + later features
- [ ] Recurring tasks.
- [ ] CSV export.
- [ ] Notifications (future).
- [ ] AI task summaries (future).

## Gantt
```
S1: ████████ tasks+members+DB
S2: ████████ dashboard+filters (v1 functional)
S3: ████████ bookings+follow-ups
S4: ████████ auth+RLS lock-down
S5: ████████ polish/later
```
