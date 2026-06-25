# find-meeting-slots

A [Claude](https://claude.ai) skill that finds open meeting slots on your Google Calendar that match **how you actually like to schedule** — not just any free time.

Ask things like *"when am I free for a 30-min next week?"* or *"find me some times Thursday afternoon,"* and the skill returns slots tailored to your stored preferences instead of a raw list of gaps.

## What it does

- Reads your Google Calendar over a date range you describe in plain language.
- Classifies events into real meetings, busy holds (focus time, lunch, OOO), optional-attendee events, and declined events — each treated according to your preferences.
- Finds valid slots using one of four **scheduling styles**:
  - **Back-to-back** — slots must touch an existing meeting on at least one edge.
  - **Buffered** — slots must keep a minimum amount of space from any meeting.
  - **Limited stretch** — back-to-back is fine, but consecutive meetings are capped at a maximum.
  - **Flexible** — any open slot within working hours qualifies.
- Outputs slots in your preferred format (default: one bullet per day, slots comma-separated).

## How preferences work

The skill is **personalized per user**. On first run it walks you through a short interview — a **fast setup** (~5 questions) or a **thorough setup** (~14 questions) — covering timezone, working hours, slot length, scheduling style, busy holds, day-of-week limits, weekends/holidays, and output format.

It then generates a preferences block for you to paste into **Settings → Personalization**:

```
## Scheduling preferences (find-meeting-slots)

- Timezone: America/New_York
- Earliest meeting start: 10:00 AM
- Latest meeting end: 5:00 PM
- Default slot length: 30 minutes
- Scheduling style: back-to-back
- Start time rounding: :00 or :30
- Skip weekends: yes
- ...
```

On every later run, the skill detects that block, parses your settings, and skips straight to finding slots. Preferences live in your user settings, so each teammate using the skill keeps their own.

## Key rules

- **Slot starts are always `:00` or `:30`** — `:15`/`:45` starts are never emitted, regardless of when an adjacent meeting ends.
- **Day-of-week is checked before any slot is emitted** — weekends and excluded days never slip through, even on a sparse calendar.
- **Blocker end times round forward to the next `:00`/`:30`** before free windows are computed (a meeting ending at 1:55 opens the window at 2:00).
- **Declined events are ignored entirely.**
- **The full list is re-emitted on every change**, never a diff.
- **Timezone handling is strict**: Google Calendar's `dateTime` field already carries the correct UTC offset and is the source of truth — the skill never double-applies an offset from the display-only `timeZone` field.

## Files

| File | Purpose |
|------|---------|
| `find-meeting-slots-SKILL.md` | The skill definition (instructions Claude follows). |
| `README.md` | This file. |

## Installation

Import `find-meeting-slots-SKILL.md` as a skill in Claude (it expects access to the Google Calendar connector for `list_events`). On first use, complete the setup interview and paste the generated preferences block into **Settings → Personalization**.
