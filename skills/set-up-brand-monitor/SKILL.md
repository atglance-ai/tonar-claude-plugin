---
name: set-up-brand-monitor
description: Set up a Tonar brand monitor so Tonar keeps following one brand, company or organisation in Swedish and Nordic TV, radio, podcasts, YouTube, TikTok and Instagram, with or without notifications. Use when the user wants to follow, monitor or "bevaka" their own brand or a competitor over time.
metadata:
  tonar-level: mcp_freemium
---

# Set up a brand monitor

A paid plan, or the free version with a Tonar login. Monitors belong to a Tonar login. A brand monitor (varumärkesbevakning) follows one brand; for a subject rather than one brand, see [set up a topic monitor](../set-up-topic-monitor/SKILL.md).

The free version keeps one brand monitor with email alerts (no push).

## Before you start

If the user is not signed in, call `sign_in` first and continue once they have. If a tool answers a plan refusal or `account_not_linked`, say plainly that monitors need a paid plan or a linked Tonar login and stop; what you can offer instead is the brand's recent mentions: `search_brands`, then `get_brand_mentions`, shown as [present mentions](../present-mentions/SKILL.md) says.

In the free version, read `list_monitors` first. If the user already has a monitor, say the free version keeps one brand monitor: delete it to choose another brand. `count_limit_reached` means the same.

## Steps

1. Understand what the user wants before you search: which brand, and why they want to follow it. Ask one short question if it is unclear.
2. `search_brands(query="<the brand's name>")`. If several brands match, ask which one the user means. Use a brand with `can_monitor` true; one that cannot be monitored can be followed with a topic monitor instead. If the brand has a `monitor_id`, the user already monitors it: show that monitor with `get_monitor(monitor_id="<monitor_id>")` instead of creating another.
   - `collecting` false: Tonar does not collect mentions of this brand yet. Tell the user so in plain words ("Vi samlar inte in omnämnanden för X än"). It can still be monitored: Tonar then switches collection on and fetches the history, which takes some time.
3. Ask whether the user wants notifications about new mentions. Nothing is on unless the user says yes.
   - Suggest email on weekdays at 08:00 first: `{"push": false, "email": {"days": ["mon", "tue", "wed", "thu", "fri"], "hours": [8]}}`. Hours are Swedish time.
   - Push (`"push": true`) reaches only the Tonar mobile app: the user needs the app and must be signed in to it. Paid plans only.
   - For none, leave `notifications` out.
4. Show the user the exact monitor you will create: the brand, the monitor's name (the brand's name unless they want another) and the notifications. Wait for their approval.
5. `create_brand_monitor(brand_id="<brand_id>", name="<only if not the brand's name>", notifications=<the user's choice>)`. The search must be from the last 30 minutes; search again if it is older. If the answer has `changed` false and a `message`, the brand was already monitored and nothing was created: show the monitor the answer holds.
6. `get_monitor(monitor_id="<monitor_id from the answer>")`. Tell the user the monitor's name, its status in their language (`status_text` is the Tonar app's Swedish text; `starting` until the monitor runs) and the `monitor_url`. For a brand Tonar did not collect yet, `history.text` says it is waiting; pass it on.

## Afterwards

- Mentions: `get_mentions(monitor_id="<monitor_id>")`, shown as [present mentions](../present-mentions/SKILL.md) says. Own filters in the monitor (paid plans): [own filters](../own-filters/SKILL.md).
- Change notifications: `update_monitor(monitor_id="<monitor_id>", notifications=<the complete new setting>)`; copy the current `notifications` from `get_monitor` and change only what the user asked for. Remove: `delete_monitor(monitor_id="<monitor_id>")`, after confirming the monitor's exact name.

## Always and never

- Talk to the user in plain everyday words, in their language. Never show tool names, field names, ids, codes or JSON; use the Tonar app's words (tonar://docs/talking-to-users).
- Never create, change or delete a monitor without the user's approval of that exact change.
- After `unknown_outcome` the change may have been made: read `list_monitors` before trying again. An error with code conflict means nothing was changed: read the monitor again and ask the user.
- Never invent a status or a result; report what the tools return.
