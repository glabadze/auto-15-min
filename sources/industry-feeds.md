# Industry feeds

The News-to-Social agent scrapes these first. Add or remove URLs in this file; do not hide sources only in the dashboard prompt.

Prefer stories from the last 48 hours. Use Firecrawl search/scrape when available; otherwise fetch the listing page and open 2–4 article URLs.

## Primary (always try)

| Source | URL | What to take |
| --- | --- | --- |
| Cursor changelog | https://cursor.com/changelog | Ship notes for cloud agents, automations, MCP |
| Cursor blog | https://cursor.com/blog | Longer product essays |
| Anthropic news / research | https://www.anthropic.com/news | Research and product, not hiring pages |
| Anthropic research | https://www.anthropic.com/research | Papers with an operator lesson |
| OpenAI blog | https://openai.com/blog | Product and research posts |
| OpenAI news | https://openai.com/news | Same |

## Industry press (second pass)

| Source | URL | Notes |
| --- | --- | --- |
| TechCrunch AI | https://techcrunch.com/category/artificial-intelligence/ | Skip fundraising-only |
| The Verge AI | https://www.theverge.com/ai-artificial-intelligence | Prefer reported pieces |
| Ars Technica | https://arstechnica.com/information-technology/ | Good for skepticism |
| Wired AI | https://www.wired.com/tag/artificial-intelligence/ | Skip lifestyle |

## Discovery queries (Firecrawl search or web search)

Run two or three, not twenty:

- `AI agents automation news`
- `Cursor cloud agents changelog`
- `Anthropic OpenAI Claude GPT agents research`

## Hard skips

- Sites that only rewrite other outlets with no extra reporting
- Affiliate roundups ("best AI tools 2026")
- Crypto / gambling / medical-miracle posts even if they mention AI
