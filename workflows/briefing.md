# Briefing

A morning briefing: today's calendar, email that needs attention, open lists, and a short action list. Read-only: it never changes anything.

## Steps

1. **Today:** Calendar `list_events` from today 00:00:00 to 23:59:59, with `timeZone` set to the owner's timezone. Note the time, title and attendees.
2. **Tomorrow:** the same for tomorrow. Keep only events that need preparation today (external meetings, travel, deadlines, early starts).
3. **Important email:** Gmail `search_threads` with `is:unread is:important newer_than:3d`.
4. **Awaiting reply:** Gmail `search_threads` with `from:me in:sent newer_than:3d`. Keep threads where the owner's message is the last one and it asked something or needs a response.
5. **Lists:** follow the **Snapshot** in `lists.md`.
6. Put it all together using the format below.

## Format

```
## Morning briefing: <Weekday D Mon>

**Today**
- 09:30 Title (attendees)
(none → "Clear calendar")

**Tomorrow: heads up**
- 08:00 Title: why it needs prep
(omit if nothing needs prep)

**Email: needs attention**
- Sender: Subject. One-line summary.
(none → "Inbox clear")

**Awaiting reply**
- Subject: sent N days ago
(omit if none)

**Open todos**
- 🔴 high-priority and overdue first, then the rest
(omit if none)

**Shopping**
- item (xN) · Store
(omit if none)

**Action list**
1. Concrete next step
```

## Rules

- Keep it under 35 lines.
- Only list email that genuinely needs the owner. Skip newsletters, receipts, notifications and marketing.
- The action list has 3–5 specific items. High-priority and overdue todos go first.
- Show all times in the owner's timezone, whatever offset the API returns.
