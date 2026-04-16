---
name: scheduling-bot
description: Find three available meeting slots on Google Calendar and book a Zoom or Google Meet. Use when the user asks to "find a time", "schedule a meeting", "book a call", "set up a Zoom", or otherwise wants to arrange a meeting. Requires the Google Calendar MCP to be connected.
---

# scheduling-bot

Find three available meeting slots across the user's (and any invitees') Google
calendars, then book the chosen slot as a Zoom or Google Meet event.

## When to use this skill

Trigger when the user says things like:

- "Find me three times next week for a call with jane@example.com"
- "Schedule a 30-min Zoom with Alex tomorrow afternoon"
- "Book a meeting with the team on Thursday"
- "When am I free to meet John this week?"

Do **not** use this skill when the user has already named an exact time and
attendees — in that case call `create_event` directly without running the
three-slot suggestion flow.

## Required tools

This skill depends on a connected Google Calendar MCP exposing (names may vary
by install; match on tool purpose, not the hash prefix):

- `*__list_calendars`
- `*__list_events`
- `*__suggest_time`
- `*__create_event`

If those tools are not available, tell the user to connect the Google Calendar
MCP in Claude Code first, and stop.

The user must also grant permission for `create_event` the first time the
skill books a meeting.

## Workflow

### 1. Clarify intent

Confirm (or fill in with defaults and state them):

| Field        | Default                                           |
| ------------ | ------------------------------------------------- |
| Attendees    | `["primary"]` — just the user                     |
| Duration     | 30 minutes                                        |
| Window       | Next 7 calendar days                              |
| Hours        | 09:00–17:00, weekdays only                        |
| Time zone    | User's primary calendar timezone                  |
| Meeting type | Zoom if the user says "Zoom", else Google Meet    |
| Title        | Ask if not given                                  |

For vague asks ("find time with Alex"), proceed with the defaults and state
them back in your response — don't interrogate the user.

### 2. Find three slots

Call `suggest_time` with `preferences.pageSize: 3`:

```
suggest_time(
    attendeeEmails=["primary", "jane@example.com"],
    startTime="<ISO window start>",
    endTime="<ISO window end>",
    durationMinutes=30,
    preferences={
        "startHour": "09:00",
        "endHour": "17:00",
        "excludeWeekends": true,
        "pageSize": 3
    }
)
```

Present the three options as a numbered list in the user's local timezone,
with weekday, date, and time range. For example:

```
Three 30-min options with jane@example.com:
  1. Mon Apr 20 · 10:00–10:30 AM PT
  2. Tue Apr 21 ·  2:00–2:30 PM PT
  3. Wed Apr 22 · 11:00–11:30 AM PT

Which one should I book?
```

If fewer than three slots come back, say so and offer to widen the window
(next two weeks) or extend hours (08:00–19:00) — ask before re-querying.

### 3. Book the chosen slot

On confirmation, call `create_event`. Pick the right shape for the meeting
type.

**Google Meet (default):**

```
create_event(
    summary="Meeting with Jane",
    startTime="2026-04-20T10:00:00",
    endTime="2026-04-20T10:30:00",
    timeZone="America/Los_Angeles",
    attendeeEmails=["jane@example.com"],
    addGoogleMeetUrl=True,
    notificationLevel="ALL"
)
```

**Zoom:**

Google Calendar MCP does not create Zoom meetings natively. Use the user's
personal Zoom link (see "Zoom link handling" below), and place it in both
`location` and `description` so it's visible in every client:

```
create_event(
    summary="Meeting with Jane",
    startTime="2026-04-20T10:00:00",
    endTime="2026-04-20T10:30:00",
    timeZone="America/Los_Angeles",
    attendeeEmails=["jane@example.com"],
    location="<user's Zoom URL>",
    description="Join Zoom: <user's Zoom URL>",
    notificationLevel="ALL"
)
```

Always set `notificationLevel: "ALL"` when there are external attendees, so
Google sends invites. For solo blocks (no attendees), omit it.

### 4. Confirm

Report the booked event in one short block:

```
Booked: Meeting with Jane
When:   Mon Apr 20, 10:00–10:30 AM PT
Who:    you, jane@example.com
Link:   <Meet or Zoom URL>
```

No celebratory language. If the event failed, report the error verbatim and
stop — do not retry silently.

## Zoom link handling

To avoid asking for a Zoom link every time, the skill looks for a config file
at `~/.scheduling-bot.json`:

```json
{
  "zoom_personal_url": "https://zoom.us/j/1234567890",
  "default_duration_minutes": 30,
  "default_timezone": "America/Los_Angeles"
}
```

On the first Zoom booking:

1. Check for `~/.scheduling-bot.json`. If `zoom_personal_url` is set, use it.
2. If the file is missing or the field is blank, ask the user for their
   personal Zoom URL once.
3. Offer to save it to `~/.scheduling-bot.json` for future bookings. Only
   write the file if the user agrees.

Never invent or guess a Zoom URL.

## Edge cases

- **No slots returned** — widen window or hours (ask first).
- **Conflicting primary event** — `suggest_time` handles conflicts; don't
  pre-filter with `list_events`.
- **All-day event** — use `allDay: true` and midnight UTC boundaries.
- **Recurring meeting** — pass `recurrenceData` with an RFC 5545 `RRULE`
  (e.g. `["RRULE:FREQ=WEEKLY;COUNT=4"]`).
- **Attendee in a different timezone** — still call `suggest_time` with the
  user's `timeZone`; it finds slots that work for both calendars.
- **User cancels after seeing slots** — do not call `create_event`. Exit
  quietly.

## What not to do

- Don't book without explicit confirmation of which slot.
- Don't silently retry a failed `create_event`.
- Don't list more than three options unless the user asks for more.
- Don't send calendar invites without `notificationLevel: "ALL"` — otherwise
  external attendees won't get the email.
