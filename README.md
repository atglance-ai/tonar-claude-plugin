# Tonar for Claude

Tonar monitors audio and video media in Sweden, Norway, Denmark and Finland:
TV and web TV, radio, podcasts, YouTube, TikTok and Instagram. This plugin
connects Claude to Tonar's MCP server at https://agents.tonar.ai/mcp and adds skills that show
Claude how to search brands and public topics, present mentions, set up brand
and topic monitors, and compare brands.

## Install

In Claude, open the directory and add **Tonar**. In Claude Code:
`/plugin install tonar` from the directory marketplace.

## What it runs and sends

- One remote MCP server, `https://agents.tonar.ai/mcp?login&surface=claude`. Installing the plugin opens Tonar's
  sign-in page: sign up with your email, or sign in with your Tonar login.
  Claude then calls Tonar's tools over HTTPS with that sign-in. Tonar
  receives each tool call's arguments (brand or topic names, periods,
  filters, the question for an analysis) and logs calls for daily limits,
  support and product analytics, as described in Tonar's privacy policy.
- Skills: plain Markdown instructions in `skills/`. Nothing in this plugin
  runs code on your machine, and it reads no local files.

## Example prompts

- What have Swedish TV, radio and podcasts said about Klarna in the last two weeks?
- What's new in my Volvo monitor since Monday?
- Compare Volvo, Tesla and Polestar in Swedish media over the last 30 days.
- Set up a brand monitor for IKEA and email me on weekdays at 08:00.

## Links

- About Tonar's MCP: https://tonar.ai/en/agents
- Privacy policy: https://tonar.ai/en/privacy
- Support: support@tonar.ai
