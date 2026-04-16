# scheduling-bot

A Claude Code skill that finds three available meeting slots on Google
Calendar and books a Zoom or Google Meet in one pass.

Ask Claude something like:

> Find me three times next week for a 30-min call with jane@example.com, then
> book the one I pick as a Zoom.

The skill will:

1. Query your Google Calendar (and the attendee's free/busy) for three open
   slots inside your preferred hours.
2. Show the three options in your local timezone.
3. Book the one you pick — as a Google Meet by default, or a Zoom using your
   saved personal Zoom link.

## Requirements

- [Claude Code](https://claude.com/claude-code)
- A connected **Google Calendar MCP** that exposes `list_calendars`,
  `list_events`, `suggest_time`, and `create_event`.
- On the first booking, grant permission for `create_event` when Claude Code
  prompts.

## Install

Clone into your Claude Code skills directory:

```bash
git clone https://github.com/hendrickPD/scheduling-bot.git \
  ~/.claude/skills/scheduling-bot
```

Restart Claude Code (or start a new session) and the skill will appear in the
available-skills list as `scheduling-bot`.

## Optional: save a personal Zoom link

Create `~/.scheduling-bot.json` so the skill doesn't ask for your Zoom URL on
every booking:

```json
{
  "zoom_personal_url": "https://zoom.us/j/1234567890",
  "default_duration_minutes": 30,
  "default_timezone": "America/Los_Angeles"
}
```

If the file is missing, the skill will ask once and offer to create it.

## Usage examples

```
Find 3 times this week to meet alex@foo.com for 45 minutes, afternoons only.
```

```
Book a recurring Monday 10am standup for the next 4 weeks as a Google Meet.
```

```
When am I free tomorrow between 1pm and 5pm for a solo focus block?
```

## Files

- [`SKILL.md`](./SKILL.md) — the skill Claude reads on activation.
- [`README.md`](./README.md) — this file.

## License

MIT
