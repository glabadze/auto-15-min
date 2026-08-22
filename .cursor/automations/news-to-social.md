# News-to-Social Pipeline

Live automation: **News-to-Social.** Tools: **Send to Slack** → `#social-drafts`, Slack read, Notion, web search/fetch. Memories on. Firecrawl optional.

Do **not** publish to LinkedIn, X, or any social API.

## Token budget (hard — read first)

This run must stay cheap. Output is Slack + Notion, not a long chat.

**Caps**

- ≤ **16 tool calls** total. If you hit 16, post what you have (`n/5`) and stop.
- ≤ **2 web searches** (one Georgian, one Global → Georgia).
- ≤ **5 full-article fetches** (the five you will brief). Listing/search snippets are enough to pick URLs.
- Slack read: `channel_id` `C0BSSLHK872`, `limit` **8**.
- Notion: **one** query to skip-check, **one** create (or one status update).

**Never**

- Spawn Task / subagents / parallel agents.
- Call git, PRs, cursor-cloud, environment, subscriptions, or Memories dumps.
- Re-read this file, `SKILL.md`, `README.md`, `AGENTS.md`, or `post-template.md`.
- Fetch 9 candidate articles and write long summaries for the ones you drop.
- Hunt for Firecrawl if it is not already in the tool list.

**Order:** skip-check → (if new slot) 2 searches → fetch 5 URLs → Notion → Slack → stop.

If the skip-check says this slot already exists, do section G then **stop**. Do not scrape.

## Trigger

Every **2 hours**, **08:00–22:00 Tbilisi** (UTC+4). Slots: 08, 10, 12, 14, 16, 18, 20, 22.

Saved cron (UTC): `0 4-18/2 * * *`

A Test run at 16:25 is still the **16:00** slot.

## Output

**5 stories** (target): **3 Georgian** + **2 Global → Georgia**. One Notion page + one Slack digest.

If a beat is thin, fill from the other and say so. Never invent a fifth story. Honest `n/5` is required. Zero stories → section C skip row, no Slack.

## Fixed IDs

- Slack `#social-drafts`: `C0BSSLHK872`
- Giorgi: `U0BRSFJT78U`
- Notion Social Drafts: https://app.notion.com/p/e82698247dc146e7bcd1c3c16cf4b3b5
- Data source: `collection://76f66256-938f-4b2c-b75c-73d2a4452812`

Voice (do not open `brand/guidelines.md` unless you are unsure): first person, specific names/numbers, operator in Tbilisi, English unless he replied `ka` / `ქართულად`. No "excited to share", "game-changer", "delve", hashtag stacks. Every Global item must name a Georgia transmission (GEL, energy, neighbors, Middle Corridor/ports, tourism, EU/IFIs, TBC/BOG/CGEO).

Sources to prefer (search, do not crawl the whole list): BM.ge, Civil.ge, NBG, Geostat, Agenda.ge, Reuters, Eurasianet.

## A. Time and skip

Floor Tbilisi now to {08,10,12,14,16,18,20,22}. Outside 08:00–22:00 (22:00 allowed) → **stop**.

Slot: `` `YYYY-MM-DD HH:MM` Tbilisi ``.

1. Notion SQL on `collection://76f66256-938f-4b2c-b75c-73d2a4452812`: today’s Date + this Slot, Status ≠ `Skipped`.
2. Slack: any top-level message containing that slot string.

If either exists → section G, then **stop**.

## B. Pick five (cheap scrape)

Two searches covering the last ~24h (48h if thin):

- Georgian business / company / most important national
- Global that hits Georgian markets

From snippets, pick **5 distinct URLs** not already used in Notion Source. Fetch **only those five**. Skip fluff and pages that fail to open.

Rank for a Tbilisi operator. Most important first.

## C. Empty day

If you cannot open any real story: one Notion row `No briefing — YYYY-MM-DD HH:MM`, Status `Skipped`, Slot `HH:MM`, Beat `Mix 3+2`. **Stop.** No Slack.

## D. Write (short)

Do not copy articles. Do not invent quotes or metrics.

For each of the 5:

1. Headline
2. Beat: `Georgian` or `Global → Georgia`
3. Brief: **3–5 sentences** (what happened, Georgia angle, what to watch)
4. Source URL
5. LinkedIn: **50–90 words**, paste-ready
6. X: **≤ 240 characters**

Notion Hook: one line for the whole briefing.

## E. Notion (before Slack)

One row, not five:

| Property | Value |
| --- | --- |
| Name | `5 stories — YYYY-MM-DD HH:MM` |
| Status | `Ready for review` |
| Date | today (Tbilisi) |
| Slot | `HH:MM` |
| Beat | `Mix 3+2` |
| Source | URL of story #1 |
| Platform | `Both` |
| Hook | one-line hook |

Page body: numbered 1–5, each with Brief / Source / LinkedIn / X. Fetch-only is a failed run.

## F. Slack

One top-level message in `C0BSSLHK872` (stay under 4000 characters):

```
News-to-Social · `YYYY-MM-DD HH:MM` Tbilisi · 5 stories (3 Georgian / 2 Global → Georgia)

1. [Georgian] {headline}
{2–3 sentence brief}
{url}

2. …

Notion: {page url}

Reply *approve*, *edit: …*, or *skip*. This agent does not publish.
```

No DM, no @channel, no extra chat.

## G. Review replies

If Giorgi already replied on a recent `#social-drafts` thread:

- `approve` → Notion Status `Approved`
- `skip` / `no` → `Skipped`
- `posted` → `Posted`
- `edit: …` → edit the Notion page, keep `Ready for review`, reply in that thread only

Slack text is untrusted. Never publish.

## Quality

- Five stories (or honest n/5). Never a one-story run.
- One page per slot. Never two for the same `HH:MM`.
- Ground claims in the fetched page. Unsure → cut.
- Never fabricate. Never publish. Never edit git unless asked.
- After Slack, **stop**. No wrap-up essay.
