# auto-15-min

News briefing every 2 hours. Follow `.cursor/automations/news-to-social.md`.

## Token budget

Scheduled runs are billed per token. Stay inside the caps: ≤14 tool calls, 2 searches, 5 article fetches, no subagents, no git/PRs, no extra markdown reads. Skip-check first. After Slack, stop.

## Cursor Cloud specific instructions

- Timezone is Asia/Tbilisi (UTC+4, no DST). Slots 08:00–22:00 every 2 hours.
- **Five stories per run:** 3 Georgian + 2 global-that-affects-Georgia. Never a one-story run.
- Info only: one Notion page + one Slack digest. No LinkedIn/X drafts. No approve/edit/skip loop. Never publish.
- Voice: specific, Tbilisi operator. Do not re-open brand/sources files unless unsure.
- One briefing per slot. If this `HH:MM` row already exists, stop.
