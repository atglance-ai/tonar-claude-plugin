---
name: whats-new
description: Tell the user what is new in their Tonar monitors since they last looked,
  without marking anything read. One overview call per monitor; up to ten new mentions
  are shown as a list, more than ten as themes, always with strong criticism in national
  news and strong praise first. Use when the user asks what has happened, what is new
  or what they missed in their monitors ("vad är nytt sedan sist?", "nya omnämnanden?").
metadata:
  tonar-level: mcp_subscription
---
# What's new

Paid plans only. On Explore and the free version, the answer says what the plan lacks: say so plainly.

This skill finds out how much is new and since when. How it is shown is in [present mentions](../present-mentions/SKILL.md): follow it.

## Steps

The user named a time (sedan igår, since Monday): skip `get_monitor`; `get_mention_overview` with `since` at that time, Swedish midnight (at most 7 days); longer: `days`.

1. Understand which monitors the user means: all of them, or one brand or topic.
2. `list_monitors` lists the user's monitors with their `monitor_id` and `status`.
3. For each monitor the user means, `get_monitor(monitor_id="<monitor_id>")`. Its `new_mentions` is what arrived since the user last looked at the monitor in the Tonar app, as the app counts it: `mentions` in `episodes`, since `since` (at most 7 days back; `reason` says why that time).
   - `new_mentions` null: Tonar cannot tell when the user last looked. Ask for a period (since Monday, the last 3 days) instead of guessing, then call `get_mention_overview` with that many `days`, as present mentions says.
4. `new_mentions.mentions` decides the rest, per monitor:
   - **0**: one line that nothing is new. No more calls for that monitor.
   - **1 or more**: `get_mention_overview(monitor_id="<monitor_id>", since="<new_mentions.since>")`, with the user's `filters` and `language`. It counts what is new, lifts strong criticism in national news and strong praise, and chooses the path: up to ten as the list, more as key numbers and themes. Present it as present mentions says, with the number from `new_mentions` in the briefing and the key numbers from the overview.
   - Themes cover whole days up to yesterday: when `since` is today, or part of the new mentions are from today, say that the themes do not include today yet and offer today's mentions as a list.
5. Tags, sorting, an opened theme and "show ten more" work as present mentions says. Keep `since` (in `filters` for `get_mentions`) in every call, so the answer stays about what is new.

## Several monitors

- Start with one line per monitor: how many new mentions in how many episodes, since when. Monitors with nothing new share one line.
- Then go through the monitors with something new, one block each with the monitor's name as heading. A monitor with strong criticism in national news comes first, then the one with the most new mentions.
- More than three monitors with something new: present the first three and offer the others by name.

## Answer

- Talk to the user in plain everyday words, in their language. Never show tool names, field names, ids, codes or JSON; use the Tonar app's words (tonar://docs/talking-to-users).
- Why it happened, how it developed or a report on it: offer an analysis (`create_analysis`, where offered) rather than paging through the new mentions.
- To pass an episode on: Share on Tonar's card, or `share_mentions(monitor_id="<monitor_id>", episode_id="<episode_id>")` for a link.
- The number in `new_mentions` and the mentions read with `filters.since` can differ: Tonar counts a mention from when it found it, and `days` still limits the publication date. The app's new count also leaves out mentions the user already opened one by one. Report both as they are, without explaining the difference unless the user asks.

## Never

- Reading never marks anything read in the Tonar app, and nothing here should: never tell the user their mentions are now marked read.
- Never invent mentions, counts, themes or trends; say plainly when nothing is new.
- Do not ask afterwards whether the update was relevant.
