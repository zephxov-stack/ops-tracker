# ops-tracker — Data Model

## members
| field | type |
|-------|------|
| id | uuid pk |
| name | text not null |
| role | text |
| email | text |
| color | text default '#6b7280' |
| user_id | uuid nullable |
| created_at | timestamptz default now() |

## tasks
| field | type |
|-------|------|
| id | uuid pk |
| title | text not null |
| description | text |
| status | text default 'todo' (todo/in_progress/completed) |
| priority | text default 'medium' (low/medium/high/urgent) |
| stage | text (e.g. 'planning','in-progress','review','done') |
| due_date | date |
| assignee_id | uuid → members.id (nullable) |
| notes | text |
| user_id | uuid nullable |
| created_at | timestamptz default now() |

Constraint: `status` in todo/in_progress/completed; `priority` in low/medium/high/urgent.

## follow_ups
| field | type |
|-------|------|
| id | uuid pk |
| task_id | uuid → tasks.id |
| note | text not null |
| due_at | timestamptz |
| done | boolean default false |
| created_at | timestamptz default now() |

## lesson_bookings
| field | type |
|-------|------|
| id | uuid pk |
| student_name | text not null |
| booking_date | date not null |
| start_time | time not null |
| duration_min | int default 60 |
| instructor_id | uuid → members.id (nullable) |
| status | text default 'scheduled' (scheduled/done/cancelled) |
| notes | text |
| user_id | uuid nullable |
| created_at | timestamptz default now() |

## RLS notes
v1: permissive read/write (demo-first). Lock-down sprint: owner-scoped (`auth.uid() = user_id`) on tasks, lesson_bookings, members.

## AI fields
None in v1. When added later: `ai_summary` (value + source + confidence + review_status) on tasks.
