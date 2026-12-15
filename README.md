# Tonar for Claude

Tonar monitors audio and video media in Sweden, Norway, Denmark and Finland:
TV and web TV, radio, podcasts, YouTube, TikTok and Instagram. This plugin
connects Claude to Tonar's MCP server at https://agents.tonar.ai/mcp and adds skills that show
Claude how to search brands and public topics, present mentions, set up brand
and topic monitors, and compare brands.

## What it runs and sends

- One remote MCP server, `https://agents.tonar.ai/mcp?login`. Installing the plugin opens Tonar's
  sign-in page: new users sign up with their email, Tonar customers sign in
  with their Tonar login. Claude then calls Tonar's tools over HTTPS with that
  sign-in. Tool calls are logged by Tonar for usage limits, support and
  product analytics.
- Skills: plain Markdown instructions in `skills/`. Nothing in this plugin
  runs code on your machine, and it reads no local files.

## Example prompts

- What have Swedish TV, radio and podcasts said about Volvo this week?
- Show recent criticism of my brand in Nordic media.
- Set up a monitor for my brand and email me on weekdays at 08:00.

## Links

- About Tonar's MCP: https://tonar.ai/agents
- Privacy policy: https://tonar.ai/en/privacy
- Support: support@tonar.ai
