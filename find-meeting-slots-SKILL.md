---
name: find-meeting-slots
description: Find available meeting slots on the user's Google Calendar that match their preferred scheduling style — back-to-back with existing meetings, buffered with space around them, capped at a max consecutive stretch, or any open slot. Use whenever the user asks to find available times, open slots, free time, when they're "free," or meeting availability — including phrasings like "when am I free for a 30-min," "find me some times next week," or "what's open on my calendar." Trigger this even for casual phrasings since the skill will personalize based on the user's stored preferences.
---

# Find Meeting Slots

This skill finds open slots on the user's Google Calendar that match how they prefer to schedule — adjacent to existing meetings, with buffer time, capped at a max consecutive stretch, or simply any open time.

## Step 1: Check for user preferences

This skill is personalized per user. Before doing anything else, look in your context for a section in the user's preferences (Settings → Personalization) that starts with the marker:

```
## Scheduling preferences (find-meeting-slots)
```

**If that section exists**, parse the values out of it and skip straight to "Step 3: Find slots."

**If it does not exist**, run the interview in Step 2 first.

## Step 2: First-run interview

Tell the user something like: "Before I find slots, I'd like to learn how you prefer to schedule. You can do a **fast setup** (~2 minutes, 5 questions) covering the essentials, or a **thorough setup** (~6 minutes, ~14 questions) that captures every preference. Anything skipped in fast setup uses a sensible default and you can refine later."

Then use `ask_user_input_v0` to ask:

> "Which setup do you want?"
> - **Fast setup (~2 min)** — covers timezone, working hours, slot length, scheduling style, and busy holds
> - **Thorough setup (~6 min)** — also covers rounding, day-of-week limits, weekends, holidays, optional-attendee handling, and output format

Based on their choice, run either Step 2a or Step 2b. Either way, ask questions in small groups (2-3 at a time) using `ask_user_input_v0` for tappable options and prose for free-text ones. Don't dump them all at once.

### Step 2a: Fast setup (5 questions)

1. **Timezone** — what timezone should slots be displayed in? (Default: America/New_York / ET)
2. **Working hours** — earliest meeting start and latest meeting end. (Sample options: "9 AM - 5 PM," "10 AM - 6 PM," "8 AM - 4 PM," other)
3. **Default slot length** — how long are the meetings they're typically trying to fit? (Options: 15, 30, 45, 60 min, ask each time)
4. **Scheduling style** — this is the core choice:
   - **Back-to-back** — slots must touch an existing meeting on at least one edge
   - **Buffered** — slots must have a minimum amount of space from any meeting
   - **Limited stretch** — back-to-back is fine, but cap consecutive meetings at a maximum
   - **Flexible** — any open slot in working hours is fine
   - Conditional follow-up: if "Buffered," ask buffer minutes (15 / 30 / 60). If "Limited stretch," ask max consecutive (2 / 3 / 4).
5. **Busy holds on calendar** — do they have non-meeting blocks (focus time, lunch, OOO, school pickup)? If yes, ask for event titles and how to treat them:
   - **Fully blocked** — can't schedule during them, but they don't count as adjacent meetings
   - **Treat as meetings** — block time AND count for adjacency / consecutive counting
   - **Ignore** — could schedule over them

Defaults applied for the skipped questions:
- Start time rounding: `:00 or :30`
- Day-of-week limits: none
- Skip weekends: yes
- Skip US holidays: ask each time
- Optional-attendee events count: no
- Output format: default (`M/DD - H:MM AM - H:MM PM`, comma-separated per day)

After answering, tell the user: "These defaults were applied automatically — let me know if any are wrong: skip weekends, ask about holidays each time, round starts to :00 or :30, optional events don't count, default output format." Then jump to "Generate preferences block" below.

### Step 2b: Thorough setup (~14 questions)

Ask all of the following:

1. **Timezone** — display timezone? (Default: America/New_York / ET)
2. **Earliest meeting start** — no meetings before what time? (Options: 8:00 AM, 9:00 AM, 10:00 AM, no limit)
3. **Latest meeting end** — no meetings after what time? (Options: 4:00 PM, 5:00 PM, 6:00 PM, no limit)
4. **Default slot length** — (Options: 15, 30, 45, 60 min, ask each time)
5. **Scheduling style** — back-to-back / buffered / limited-stretch / flexible. Same conditional follow-ups as fast setup.
6. **Buffer minutes** (conditional)
7. **Max consecutive meetings** (conditional)
8. **Start time rounding** — (Options: :00 only, :00 or :30). Slot starts are always on :00 or :30; :15/:45 starts and "no rounding" are not supported (see Step 5).
9. **Day-of-week limits** — free text (e.g., "no Fridays after 2 PM")
10. **Skip weekends?** — Yes / No
11. **Skip US federal holidays?** — Yes / No / Ask each time
12. **Busy holds** — same as fast setup
13. **Optional-attendee events** — should they count for adjacency / consecutive counting? (No [recommended] / Yes / Ask each time)
14. **Output format** — default vs. custom (24-hour time, one slot per line, table, etc.)

### Generate preferences block

After collecting answers (from either path), produce the block in the exact format below and tell the user to paste it into Settings → Personalization. Use a fenced code block so they can copy cleanly. After they confirm they've pasted it, proceed to Step 3.

**Preferences block template:**

````
## Scheduling preferences (find-meeting-slots)

- Timezone: <e.g., America/New_York>
- Earliest meeting start: <e.g., 10:00 AM>
- Latest meeting end: <e.g., 5:00 PM>
- Default slot length: <e.g., 30 minutes>
- Scheduling style: <back-to-back / buffered / limited-stretch / flexible>
- Buffer minutes: <only if buffered, e.g., 30>
- Max consecutive meetings: <only if limited-stretch, e.g., 3>
- Start time rounding: <e.g., :00 or :30>
- Day-of-week limits:
  - <e.g., Friday: no meetings after 2:00 PM>
- Skip weekends: <yes / no>
- Skip US federal holidays: <yes / no / ask>
- Busy holds: <none / fully-blocked / treat-as-meetings / ignore>
- Busy hold event titles (if applicable):
  - <event title or partial match>
- Optional-attendee events count: <no / yes / ask>
- Output format: <default / describe custom format>
````

## Step 3: Find slots

1. **Determine the date range** from the user's request (e.g., "tomorrow through end of next week"). Apply "skip weekends" and "skip holidays" preferences.

2. **Fetch calendar events** with `Google Calendar:list_events`. Pass `timeZone` matching the user's preference.

3. **Classify each event** based on preferences:
   - **Real meetings** — anything not in another category.
   - **Busy holds** — events matching the user's busy-hold title list, plus any `eventType: outOfOffice`. Treatment depends on the `Busy holds` preference.
   - **Optional events** — events where the user is `optionalAttendee: true`. Treatment depends on the `Optional-attendee events count` preference.
   - **Skip entirely** — declined events; events the user told us to ignore.

4. **Apply the scheduling style** to find valid slots within working hours. **Before computing any free windows, round each blocker's end time *forward* to the next `:00`/`:30` increment** — a meeting ending at 1:55 opens the free window at 2:00, not 1:55. Never anchor a window to a raw, off-increment end time. Then the logic branches:

   **Back-to-back mode:**
   For each gap between blocks, find windows of slot-length where at least one edge touches a real meeting (or an optional/busy event the user said should count). A slot touching only ignored or fully-blocked-non-counting events is invalid — it would create a standalone meeting.

   **Buffered mode:**
   For each gap, find windows of slot-length where BOTH edges have at least `buffer_minutes` of space from any blocker (meetings + busy holds + optional events if counted). The slot must sit cleanly in the middle of an open window.

   **Limited-stretch mode:**
   Treat back-to-back as valid (same as back-to-back mode), but additionally count consecutive meetings. A "stretch" is meetings separated by 0 minutes (or whatever rounding tolerance applies — typically <5 min). If adding this candidate slot would push the consecutive count above `max_consecutive`, drop it. Busy holds counted as meetings contribute to the count; busy holds set to `fully-blocked` (non-counting) do not.

   **Flexible mode:**
   Any window of slot-length that doesn't overlap any blocker (meetings + busy holds + optional if counted) is valid. Anchors don't matter.

5. **Enforce `:00`/`:30` start times as a hard rule.** Every emitted slot must start exactly on `:00` or `:30` — `:15` and `:45` starts are **never** valid, regardless of when an adjacent anchor ends. If snapping a slot's start to the next `:00`/`:30` breaks adjacency in back-to-back mode, drop the slot rather than emit a `:15`/`:45` start. Apply any time-of-day limits here too. When in doubt, drop rather than include a slot that violates the user's style.

6. **Verify the day of week before emitting any slot.** For each candidate slot, compute the weekday of its date explicitly and confirm it satisfies the user's `Skip weekends` and `Day-of-week limits` preferences **before** adding it to the output. Never infer that a day is excluded just because the calendar looks empty or sparse that day — a quiet Saturday is still a Saturday. This is a required gate: no slot may be emitted until its day-of-week has been checked.

7. **Output** in the user's preferred format. Default format: bulleted list, one bullet per day, slots comma-separated:
   ```
   - M/DD - H:MM AM - H:MM PM, H:MM AM - H:MM PM, ...
   ```
   If a day has no valid slots, omit it unless the user might wonder why — then call it out. **When the user asks for changes, always re-emit the full updated list rather than a diff**, so they have a clean copy.

## Universal rules (always apply)

- **Declined events are ignored entirely** — neither block time nor count.
- **Slot starts are always `:00` or `:30`** — `:15`/`:45` starts are never valid, no matter what time an anchor ends.
- **Check the day of week before emitting any slot** — never let a weekend or excluded day slip through because the calendar looked sparse.
- **Round blocker end times forward to `:00`/`:30` before computing free windows** — an off-increment end (e.g. 1:55) opens the window at the next increment (2:00).
- **Re-emit the full list on every change**, never a diff.
- **The user's timezone preference governs display**, but parse incoming calendar data using its native offsets (see "Timezone handling" below).

## CRITICAL: Timezone handling

Google Calendar's `list_events` returns events with two timezone-related fields:
- `start.dateTime` — an ISO 8601 string that **already includes the correct UTC offset** (e.g., `-04:00` for ET during DST).
- `start.timeZone` — a display-only field that may say `America/Los_Angeles` or another zone.

**The `dateTime` is the source of truth.** Do NOT apply an additional offset based on the `timeZone` field. If `dateTime` is `2026-05-21T11:30:00-04:00` and `timeZone` is `America/Los_Angeles`, the meeting is at **11:30 AM ET** (not 2:30 PM ET).

### The hand-transcription trap (READ THIS BEFORE WRITING CODE)

The most common way this rule gets violated is **hand-transcribing events into a Python script** instead of parsing the API response programmatically. When transcribing, the brain sees `timeZone: America/Los_Angeles` and "helpfully" converts the dateTime to ET, doubling the offset.

**Wrong (what fails):**

```python
# Looking at raw event: dateTime "2026-05-29T12:00:00-04:00", timeZone "America/Los_Angeles"
# Brain thinks: "12pm Pacific, so 3pm ET" and writes:
events = [
    ("2026-05-29T15:00:00-04:00", "2026-05-29T16:00:00-04:00", "All-Hands (12pm PT = 3pm ET)"),
    # ^ WRONG. The dateTime already said -04:00 = ET. Actual meeting is noon ET.
]
```

**Right (the only safe approach):**

Parse the raw JSON response and read `dateTime` directly with `datetime.fromisoformat()`. The offset in the string is the truth. Never write event times by hand into source code:

```python
import json
from datetime import datetime

with open("calendar_response.json") as f:
    response = json.load(f)

events = []
for ev in response["events"]:
    if ev.get("status") == "cancelled":
        continue
    start = ev.get("start", {}).get("dateTime")
    end = ev.get("end", {}).get("dateTime")
    if not start or not end:
        continue  # all-day event, handle separately
    events.append({
        "start": datetime.fromisoformat(start),  # offset is in the string; trust it
        "end": datetime.fromisoformat(end),
        "summary": ev.get("summary", ""),
        # ... other fields
    })
```

If a tool result is too large to fit in context and gets saved to disk, **load it from disk in Python** rather than transcribing the visible portion. The transcription step is where the timezone error sneaks in.

### Quick sanity check before reporting slots

Before sending slots to the user, spot-check one or two events from the raw response: pick an event you remember the dateTime of, and confirm your final analysis treats it at the time literally shown in `dateTime` (after converting only via the offset already embedded in the string). If something feels off by a multiple of 3 hours, the LA-double-offset bug is the prime suspect.

## Updating preferences later

If the user changes their mind ("actually, no meetings before 11 AM from now on" or "switch me to buffered mode with 30 min buffer"), update the preferences block and emit the full new version for them to paste into Settings → Personalization. Don't try to modify the skill file itself — preferences live in user settings so each teammate has their own.

## Worked example (back-to-back mode)

This example illustrates back-to-back mode. In buffered mode, the valid slots would be ones with space around them; in limited-stretch mode, valid slots would depend on the consecutive count; in flexible mode, all open slots would qualify.

User preferences:
- Earliest start: 10:00 AM, latest end: 5:00 PM
- Slot length: 30 min, rounding: :00 or :30
- Scheduling style: back-to-back
- Busy holds: fully-blocked (non-counting)
- Optional-attendee events count: no

Events on a hypothetical Thursday:
- 8:30 - 9:30 AM ET: Personal block (busy hold)
- 11:30 AM - 12:00 PM ET: Meeting A (real meeting)
- 12:00 - 12:30 PM ET: Meeting B (real meeting)
- 3:30 - 4:00 PM ET: Meeting C — user is optional (not counted)
- 4:00 - 4:50 PM ET: Personal block (busy hold)

Valid slots (30 min, :00/:30 start, ≥10 AM, adjacent to a real meeting):
- **11:00 - 11:30 AM** — ends right when Meeting A starts ✓
- **12:30 - 1:00 PM** — starts right when Meeting B ends ✓

Invalid:
- 10:00 - 10:30 AM — nothing adjacent (the 8:30 personal block is fully-blocked-non-counting)
- 1:00 - 1:30 PM — Meeting B ended at 12:30, gap too wide
- 3:30 - 4:00 PM — Meeting C is optional (not counted); the personal block isn't an anchor

Output: `- M/DD - 11:00 AM - 11:30 AM, 12:30 PM - 1:00 PM`
