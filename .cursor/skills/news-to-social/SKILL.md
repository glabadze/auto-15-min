---
name: news-to-social
description: Every-two-hours pipeline that scrapes 60% Georgian business/company/top news and 40% global stories that affect Georgian markets, rewrites one take through Giorgi's brand guidelines, and files a ready-to-review LinkedIn/X draft in Notion plus Slack. Use when running News-to-Social, drafting from a URL, or reviewing social drafts.
---

# News-to-Social

## When to use

A scheduled Cursor Automation (every 2 hours, 08:00–22:00 Tbilisi) or a manual "run news-to-social" request.

## Steps

1. Read `brand/guidelines.md` and `sources/industry-feeds.md`.
2. Follow `.cursor/automations/news-to-social.md` for IDs, skip rules, **60/40 mix**, and Slack/Notion order.
3. Decide Beat from the last 10 non-skipped drafts (target 60% `Georgian`, 40% `Global → Georgia`).
4. Scrape that beat with Firecrawl if connected; else search + fetch.
5. Write LinkedIn + X from `references/post-template.md`.
6. Create the Notion Social Drafts row **before** Slack (include Beat + Slot).
7. Post once to `#social-drafts`. Do not publish.

## Quality

If the take could apply to any country by swapping the proper nouns, rewrite or skip. Global posts need a Georgia-market sentence.
