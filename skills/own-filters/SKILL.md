---
name: own-filters
description: Work with the user's own filters (tags, "egna filter" or "taggar") inside a Tonar brand monitor. List them, create one, change its name or instruction, switch its notifications, delete it, and read only the mentions that have a filter. Use when the user wants to pick out one kind of mention in a brand monitor, such as a product, a person or an issue.
metadata:
  tonar-level: mcp_subscription
---

# Own filters

Paid plans only. An own filter is a tag inside one of the user's brand monitors: its instruction says in plain words which of that monitor's mentions get the tag. Filters exist only in brand monitors. If the user has no brand monitor yet, start with [set up a brand monitor](../set-up-brand-monitor/SKILL.md).

## Find the monitor and its filters

1. Understand what the user wants to pick out, and why, before you create anything.
2. `list_monitors` gives the `monitor_id` of the brand monitor (its `kind` is brand).
3. `list_monitor_tags(monitor_id="<monitor_id>")` lists the filters with their `tag_id`, name and notifications. Add `include_instruction=true` only when the user asks which mentions a filter covers.

## Create

1. Agree on a short `name` and an `instruction` in plain words: which mentions get the filter, and which do not.
2. Ask whether the user wants notifications for this filter. Nothing is on unless the user says yes.
   - Suggest email on weekdays at 08:00 first: `{"push": false, "email": {"days": ["mon", "tue", "wed", "thu", "fri"], "hours": [8]}}`. Hours are Swedish time.
   - Push (`"push": true`) reaches only the Tonar mobile app: the user needs the app and must be signed in to it.
   - For none, leave `notifications` out.
3. Show the exact name, instruction and notifications, and wait for the user's approval.
4. `create_monitor_tag(monitor_id="<monitor_id>", name="<name>", instruction="<instruction>", notifications=<the user's choice>)`. If the monitor already has a filter with this name, nothing is created: the answer has `changed` false, a `message` and that filter. Change it with `update_monitor_tag` instead.

## Change

Show the exact change and get approval first. Only what you pass changes.

- Name: `update_monitor_tag(monitor_id="<monitor_id>", tag_id="<tag_id>", name="<new name>")`.
- Instruction: `update_monitor_tag(monitor_id="<monitor_id>", tag_id="<tag_id>", instruction="<new instruction>")`. It decides which mentions get the filter from now on.
- Notifications: `update_monitor_tag(monitor_id="<monitor_id>", tag_id="<tag_id>", notifications=<the complete new setting>)`. Always send both `push` and `email`: copy the filter's current `notifications` from `list_monitor_tags` and change only what the user asked for. `"email": null` means no email.
- Delete: `delete_monitor_tag(monitor_id="<monitor_id>", tag_id="<tag_id>")`, after confirming the filter's exact name with the user.

## Read the mentions with a filter

`get_mentions(monitor_id="<monitor_id>", filters={"tag_ids": ["<tag_id>"]})` answers only the mentions with that filter; `filters.stance` and `filters.coverage` narrow further. Each mention's `tags` names its filters. Show them as [present mentions](../present-mentions/SKILL.md) says, and say plainly when there are none.

## Never

- Talk to the user in plain everyday words, in their language. Never show tool names, field names, ids, codes or JSON; use the Tonar app's words (tonar://docs/talking-to-users).
- Never create, change or delete a filter without the user's approval of that exact change.
- After `unknown_outcome` the change may have been made: read `list_monitor_tags` before trying again. An error with code conflict means nothing was changed: read the filter again and ask the user.
- Never invent mentions or counts; report what the tools return.
