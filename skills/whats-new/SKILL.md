---
name: whats-new
description: Tell the user what is new in their Tonar monitors since they last looked, without marking anything read. Use when the user asks what has happened, what is new or what they missed in their monitors ("vad är nytt sedan sist?").
metadata:
  tonar-level: mcp_subscription
---

# What's new

Paid only. On Explore and Freemium, say that monitors need a paid MCP account (sales@tonar.ai).

## Steps

1. Understand which monitors the user means (all of them, or one brand or topic) and whether they want the headline numbers or the mentions themselves.
2. `list_monitors` lists the user's monitors with their `monitor_id` and `status`.
3. For each monitor the user means, `get_monitor(monitor_id="<monitor_id>")`. Its `new_mentions` is what arrived since the user last looked at the monitor in the Tonar app, as the app counts it: `mentions` in `episodes`, since `since` (at most 7 days back; `reason` says why that time).
   - When `new_mentions` is null, Tonar cannot tell when the user last looked: ask the user for a period (such as since Monday, or the last 3 days) instead of guessing.
4. Read the new mentions of a monitor with something new: `get_mentions(monitor_id="<monitor_id>", days=7, filters={"since": "<new_mentions.since>"})`. With a period from the user, use `days` alone, or `filters.since` with the time they gave. Add `filters.national_news` true when the user only wants national news media.
5. Follow `next_cursor` only if the user wants more.

## Answer

- Talk to the user in plain everyday words, in their language. Never show tool names, field names, ids, codes or JSON; use the Tonar app's words (tonar://docs/talking-to-users).
- Per monitor: how many new mentions in how many episodes since when, in the user's language. A monitor with `mentions` 0 has nothing new: say so in one line.
- Then the notable new mentions, national news first (`national_news` true), shown as [present mentions](../present-mentions/SKILL.md) says.
- The numbers in `new_mentions` and the mentions read with `filters.since` can differ: Tonar counts a mention from when it found it, and `days` still limits the publication date. The app's new count also leaves out mentions the user already opened one by one, so it can be lower than what `get_mentions` with `filters.since` returns. Report both as they are.

## Never

- Reading never marks anything read in the Tonar app, and nothing here should: never tell the user their mentions are now marked read.
- Never invent mentions, counts or trends; say plainly when nothing is new.
- Do not ask afterwards whether the update was relevant.
