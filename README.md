# auto-15-min

Cursor Automations for Giorgi (Tbilisi). Specs live in `.cursor/automations/`.

**News-to-Social is a new automation.** It is not an update to Tbilisi 15-min time log. Create it separately at [cursor.com/automations/new](https://cursor.com/automations/new).

## News-to-Social

Weekday scrape → brand rewrite → **ready-to-review** LinkedIn/X draft. The agent does not publish.

- **When:** 09:00 Tbilisi, Monday–Friday (UTC cron `0 5 * * 1-5`)
- **Slack (private):** `#social-drafts` (`C0BSSLHK872`)
- **Notion:** [News-to-Social](https://app.notion.com/p/3c358e8f48088104800dd63f41f9be02) — database [Social Drafts](https://app.notion.com/p/e82698247dc146e7bcd1c3c16cf4b3b5)
- **Brand:** [brand/guidelines.md](brand/guidelines.md)
- **Sources:** [sources/industry-feeds.md](sources/industry-feeds.md)
- **Prompt to paste:** [.cursor/automations/news-to-social.md](.cursor/automations/news-to-social.md)

Each run:

1. Skip if a draft for today's Tbilisi date already exists.
2. Scrape industry URLs (Firecrawl if connected; otherwise search + fetch).
3. Pass the chosen story through brand guidelines.
4. Write one Notion row (`Ready for review`) **before** Slack.
5. Post the paste-ready copy to `#social-drafts`. Reply `approve`, `edit: …`, `skip`, or `posted`.

## Create a new automation (do not edit an existing one)

This Cloud Agent cannot click Save in the Automations dashboard. Add a **new** automation — do not open Tbilisi 15-min time log and replace its prompt.

1. Open **[cursor.com/automations/new](https://cursor.com/automations/new)** (New automation).
2. Name it **News-to-Social**. Leave the time-log automation untouched.
3. Confirm Slack is connected: [Integrations](https://www.cursor.com/dashboard/integrations).
4. Invite `@Cursor` in `#social-drafts` with `/invite @Cursor` if the picker does not list it.
5. Optional: connect the [Firecrawl plugin](https://cursor.com/marketplace/firecrawl) and set `FIRECRAWL_API_KEY` in Cloud Agent secrets. Without it, the agent still fetches pages with built-in web tools.
6. Set timezone to **Asia/Tbilisi** if a picker is shown; otherwise use the UTC cron above.
7. Paste the prompt from [`.cursor/automations/news-to-social.md`](.cursor/automations/news-to-social.md).
8. Tools: Send to Slack → `#social-drafts`, Slack MCP, Notion, Firecrawl MCP if listed, Memories. Attach this repository.

Until that new automation is saved, a Test run or this conversation is the only way the pipeline fires.
