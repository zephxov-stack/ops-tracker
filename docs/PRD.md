# ops-tracker — PRD

## Problem
Small ops teams track tasks, lesson bookings, and follow-ups across spreadsheets, sticky notes, and WhatsApp. Nothing is centralized; due dates slip; ownership is unclear.

## Target user
Operations manager or team leader at a small business (2–15 people). Manages tasks, lesson bookings, priorities, and follow-ups daily.

## Core objects
- **Task** — title, description, status (todo/in_progress/completed), priority (low/medium/high/urgent), stage, due_date, assignee_id, notes, created_at.
- **Member** — name, role, email (nullable), color (for UI avatars).
- **Lesson Booking** — student_name, date, time, duration, instructor_id (→ member), status (scheduled/done/cancelled), notes.
- **Follow-up** — task_id, note, due_at, done (bool).

## MVP (v1) checklist
- [ ] Create a task, assign to a member, set due date, priority, stage.
- [ ] Mark task completed; change status.
- [ ] Add notes and follow-ups to a task.
- [ ] Create/schedule a lesson booking linked to an instructor.
- [ ] Dashboard: overdue, due soon (≤3 days), completed this week, all open tasks.
- [ ] Filter by member and priority.
- [ ] Empty/loading/error states on every screen.

## Non-goals (v1)
Chat, complex reports, payments/invoicing, AI features, multi-tenant orgs, calendar sync, email notifications.

## Success criteria
An ops manager logs in, sees 3 overdue tasks in red at the top, opens one, marks it completed, and the dashboard updates instantly with the task moved to the "completed this week" list — end to end, in under 30 seconds.
