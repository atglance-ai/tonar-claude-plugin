---
name: set-up-topic-monitor
description: Set up a Tonar topic monitor so Tonar keeps following a subject (an issue, an industry question, a product area) in Swedish and Nordic TV, radio, podcasts, YouTube, TikTok and Instagram, with or without notifications. Use when the user wants to follow, monitor or "bevaka" a topic rather than one brand, or a brand that search_brands cannot find, or to change what a topic monitor follows.
metadata:
  tonar-level: mcp_subscription
---

# Set up a topic monitor

Paid only. Monitors belong to a Tonar login. A topic monitor (ämnesbevakning) follows a subject the user describes in their own words; Tonar writes what counts and never shows it. For one brand, see [set up a brand monitor](../set-up-brand-monitor/SKILL.md).

## Before you start

If the user is not signed in, call `sign_in` first. If a tool answers `upgrade_required` or `account_not_linked`, explain that monitors need a paid account or a Tonar login (sales@tonar.ai) and stop; offer Tonar's public topics (step 2) instead.

## Steps

1. Understand the subject first: what the user wants to follow, why, and what should not count.
   - Before creating, ask exactly ONE narrowing question: an aspect, an organisation, a place or an event. For example, for "beredskap": "Gäller det beredskap för fysisk infrastruktur?"
2. `list_public_topics(query="<part of the topic's name>")`: a curated public topic may already cover it (shorten matpriser to mat). `get_public_topic(topic_id="<topic_id>")` says what it covers; `get_topic_mentions(topic_id="<topic_id>")` reads its mentions.
3. Agree with the user on one sentence in their own words, narrowed by their answer, and on the monitor's name. For a topic as it concerns one brand, say so in the sentence or add an [own filter](../own-filters/SKILL.md) to that brand's monitor.
4. Ask whether the user wants notifications about new mentions. Nothing is on unless the user says yes.
   - Suggest email on weekdays at 08:00 first: `{"push": false, "email": {"days": ["mon", "tue", "wed", "thu", "fri"], "hours": [8]}}`. Hours are Swedish time.
   - Push (`"push": true`) reaches only the Tonar mobile app: the user needs the app and must be signed in to it.
   - For none, leave `notifications` out.
5. Show the user the name, the sentence and the notifications, and wait for their approval.
6. `create_topic_monitor(name="<the approved name>", sentence="<the approved sentence>", notifications=<the user's choice>)`. If the answer has a `scope_question`, nothing is saved yet: ask the user that question with exactly its options, then call again with the same arguments plus `answer`.
   - `topic_too_broad` (also after `topic_change`): nothing was saved; the topic would catch far too much. Say so plainly, ask one more narrowing question, then call again with the narrowed words.
7. Tell the user the `confirmation` sentence and the monitor's name. Then `get_monitor(monitor_id="<monitor_id from the answer>")`: the status in their language and the `monitor_url`. `history` shows the historical results: counters only, never a percentage.

## Change what it follows

- Agree with the user on what should change, in their own words (for example "ta inte med sport"). It applies to new episodes from now on; what the monitor found stays.
- After their approval: `update_monitor(monitor_id="<monitor_id>", topic_change="<their words>")`. Tell the user the `confirmation` sentence: it is what the monitor follows now. A brand monitor cannot be changed this way.

## Afterwards

- Mentions: `get_mentions(monitor_id="<monitor_id>")`, shown as [present mentions](../present-mentions/SKILL.md) says.
- Remove: `delete_monitor(monitor_id="<monitor_id>")`, after confirming the monitor's exact name.

## Always and never

- Talk to the user in plain everyday words, in their language. Never show tool names, field names, ids, codes or JSON; use the Tonar app's words (tonar://docs/talking-to-users).
- Never save, change or delete a monitor without the user's approval of that exact change.
- After `unknown_outcome` the change may have been made: read `list_monitors` or `get_monitor(monitor_id="<monitor_id>")` before trying again.
- If Tonar cannot set up topic monitors right now, say so and try again later; never write a topic yourself.
- Never show or talk about keywords or the rules Tonar writes; say what the monitor follows, in the user's words.
- Never invent a status, a count or a result; report what the tools return.
