---
name: news-to-social
description: Daily pipeline that scrapes industry news, rewrites one story through Giorgi's brand guidelines, and files a ready-to-review LinkedIn/X draft in Notion plus Slack. Use when running the News-to-Social automation, drafting thought leadership from a URL, or reviewing social drafts.
---

# News-to-Social

## When to use

A scheduled Cursor Automation (weekdays 09:00 Tbilisi) or a manual "run news-to-social" request.

## Steps

1. Read `brand/guidelines.md` and `sources/industry-feeds.md`.
2. Follow `.cursor/automations/news-to-social.md` for IDs, skip rules, and Slack/Notion order.
3. Scrape with Firecrawl if the MCP is connected; else search + fetch.
4. Pick one story. Write LinkedIn + X from `references/post-template.md`.
5. Create the Notion Social Drafts row **before** Slack.
6. Post once to `#social-drafts`. Do not publish.

## Quality

If the take could apply to any article by swapping the proper nouns, rewrite or skip.
