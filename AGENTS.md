# auto-15-min

News-to-social pipeline every 2 hours. Follow `.cursor/skills/news-to-social/SKILL.md` and `.cursor/automations/news-to-social.md`.

## Cursor Cloud specific instructions

- Timezone is Asia/Tbilisi (UTC+4, no DST). Slots 08:00–22:00 every 2 hours.
- Mix: 60% Georgian business/company/top news, 40% global only when it affects Georgian markets.
- Write drafts to the Notion Social Drafts database (set Beat + Slot), then Slack `#social-drafts`. Never publish to social networks.
- Brand voice is `brand/guidelines.md`. Sources are `sources/industry-feeds.md`. Do not contradict them.
- Firecrawl is optional. If the MCP is missing, search and fetch the same URLs.
- One draft per slot. If this `HH:MM` row already exists, stop.
