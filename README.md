# auto-15-min

Cursor Automations for Giorgi (Tbilisi). Specs live in `.cursor/automations/`.

**News-to-Social is a new automation.** It is not an update to Tbilisi 15-min time log. Create it separately at [cursor.com/automations/new](https://cursor.com/automations/new).

## Token cost (read this)

Each scheduled slot starts a **new cloud agent**. Eight slots/day on GPT-5.6 Sol with a wide scrape is what burned usage.

Keep the 5-story mix. Cut spend by making each run short:

1. Open [News-to-Social.](https://cursor.com/automations/63226223-9dbb-11f1-a7d1-d6b4613131ce).
2. Re-paste [`.cursor/automations/news-to-social.md`](.cursor/automations/news-to-social.md) into **Agent Instructions** and Save. Git does not update the dashboard.
3. Change the **model** from GPT-5.6 Sol to **Composer 2.5** (or the cheapest model that still writes a usable brief). This is the largest saving.
4. Turn **off Open Pull Request**. This job must not open PRs.
5. Leave Memories on. Do not add extra MCPs.

Per run the prompt now caps: 16 tool calls, 2 searches, 5 article fetches, no subagents, short LinkedIn (50–90 words). Skip-checks must not scrape.

If it is still too expensive, drop the cron to four slots (`0 8,12,16,20 * * *` Tbilisi, or UTC `0 4,8,12,16 * * *`) instead of every two hours.

This long builder chat also consumes tokens. Use Slack `approve` / `edit` / `skip` on drafts; do not keep a cloud agent open to babysit the automation.

## News-to-Social

Every **2 hours** (08:00–22:00 Tbilisi) scrape → **5 stories to inform you** → Notion page + Slack digest. The agent does not publish.

Each run (60/40 of five):

- **3 Georgian** — business, company, or the most important national story
- **2 global** — only if it affects Georgian markets (GEL, energy, neighbors, Middle Corridor, EU/IFIs, listed Georgian names)

- **When:** `0 8-22/2 * * *` in Asia/Tbilisi, or UTC `0 4-18/2 * * *`
- **Slack (private):** `#social-drafts` (`C0BSSLHK872`)
- **Notion:** [News-to-Social](https://app.notion.com/p/3c358e8f48088104800dd63f41f9be02) — database [Social Drafts](https://app.notion.com/p/e82698247dc146e7bcd1c3c16cf4b3b5)
- **Brand:** [brand/guidelines.md](brand/guidelines.md)
- **Sources:** [sources/industry-feeds.md](sources/industry-feeds.md)
- **Prompt to paste:** [.cursor/automations/news-to-social.md](.cursor/automations/news-to-social.md)

Each run:

1. Skip if this 2-hour slot already has a briefing.
2. Scrape a pool; pick **3 Georgian + 2 Global → Georgia**.
3. Write **one** Notion page with all 5 (briefs + LinkedIn/X) **before** Slack.
4. Post a 5-item digest to `#social-drafts`. Reply `approve`, `edit: …`, `skip`, or `posted`.

After changing the prompt in git, **re-paste** [`.cursor/automations/news-to-social.md`](.cursor/automations/news-to-social.md) into the live automation Agent Instructions, set a cheaper model, and Save. The dashboard does not auto-update from GitHub.

## Step by step: Slack + Notion on every run

Each run **writes Notion first**, then posts the same draft to Slack. Both destinations already exist:

- Slack: private `#social-drafts` (`C0BSSLHK872`)
- Notion: [News-to-Social](https://app.notion.com/p/3c358e8f48088104800dd63f41f9be02) → [Social Drafts](https://app.notion.com/p/e82698247dc146e7bcd1c3c16cf4b3b5)

### 1. Connect Slack

1. Open [cursor.com/dashboard/integrations](https://www.cursor.com/dashboard/integrations).
2. Connect **Slack** for workspace **15 minute**.
3. Open `#social-drafts` and type `/invite @Cursor`. The Cursor bot must be a member or scheduled posts will not land (or will post as you and not notify your phone).

### 2. Connect Notion

1. Same Integrations page: connect **Notion**.
2. Grant the Cursor integration access to the **News-to-Social** page and the **Social Drafts** database (or to the whole workspace).
3. Confirm you can open [Social Drafts](https://app.notion.com/p/e82698247dc146e7bcd1c3c16cf4b3b5).

### 3. Create a **new** automation (do not edit an existing one)

This Cloud Agent cannot click Save in the Automations dashboard. Do not open Tbilisi 15-min time log and replace its prompt.

1. Open **[cursor.com/automations/new](https://cursor.com/automations/new)**.
2. Name it **News-to-Social**.
3. Trigger: scheduled, timezone **Asia/Tbilisi**, cron `0 8-22/2 * * *`. If there is no timezone picker, use UTC `0 4-18/2 * * *`.
4. Repository: `glabadze/auto-15-min` (branch `main` after this PR merges; until then the prompt file is on this branch).
5. Paste the full prompt from [`.cursor/automations/news-to-social.md`](.cursor/automations/news-to-social.md).
6. Model: **Composer 2.5** (or cheaper). Do not leave GPT-5.6 Sol on a 2-hour schedule.

### 4. Tools (keep the list small)

Fewer tools means fewer tokens spent reading schemas.

| Tool | Setting |
| --- | --- |
| **Send to Slack** | Channel **`#social-drafts`** (not `#time-log`) |
| **Slack** (read) | Needed so it can see private `#social-drafts` and your `approve` / `skip` replies |
| **Notion** | Needed so it can create the Social Drafts row |
| Memories | On (mix + dedupe) |
| Open Pull Request | **Off** |
| Firecrawl | Off unless you already use it |

If either Slack or Notion is off, that side will be silent.

### 5. Save, then Test run

1. Save / activate the automation.
2. Click **Test run**.
3. Wait until it finishes.
4. Check **Notion** first: one Social Drafts row named `5 stories — …`, Beat `Mix 3+2`, five numbered stories on the page.
5. Check **Slack** `#social-drafts`: one digest with **five** headlines/briefs and a Notion link.
6. Reply `approve`, `edit: …`, `skip`, or `posted` on that Slack message. The next run should update the Notion Status.

If Notion has a row but Slack does not: `@Cursor` is not in the channel, or Send to Slack is aimed at the wrong channel.  
If Slack has a message but Notion does not: Notion tool is off, or the integration cannot see Social Drafts.

Until this new automation is saved, only a Test run or this conversation writes both places.
