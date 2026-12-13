# ops-tracker — Intelligence Layer

## v1 status
**No AI in v1.** All ranking and structuring is rule-based SQL/logic.

## Messy inputs (future)
Free-text task entry like "fix the printer tomorrow urgent ask Jen" → structured task. Auto-extract: title, assignee (match member), due_date (relative→absolute), priority.

## Auto-structure schema (future)
```json
{
  "title": "Fix the printer",
  "assignee_name": "Jen",
  "due_date": "2025-01-16",
  "priority": "urgent",
  "source": "free-text",
  "confidence": 0.82
}
```

## Events to track (future)
- task.created, task.completed, task.overdue, followup.due, booking.scheduled

## Scoring rules (v1 rule-based)
- **Overdue**: due_date < today AND status ≠ completed → rank 1 (top, red).
- **Due soon**: due_date ≤ today+3 AND status ≠ completed → rank 2 (yellow).
- **Open**: status in (todo, in_progress) → rank 3.
- **Completed**: status = completed → rank 4 (bottom, green).
Within each bucket, sort by priority (urgent→high→medium→low), then due_date asc.

## What gets ranked
Dashboard task list — sorted by the rules above.

## v1 vs later
v1: rule-based sort only. Later: AI summary per task, smart assignment suggestions, natural-language task creation.
