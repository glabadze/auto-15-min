---
name: news-to-social
description: Cheap every-two-hours info briefing: 5 stories (3 Georgian, 2 Global → Georgia) to Notion and Slack. No social drafts, no approve/edit loop. Do not spawn subagents.
---

# News-to-Social

Follow `.cursor/automations/news-to-social.md`. Info only.

## Cheap path

1. Skip-check Notion + Slack (limit 8). If this slot exists, stop.
2. Two web searches. Fetch only the 5 URLs you will brief.
3. One Notion page (briefs + sources), then one Slack digest. Stop.
4. ≤ 14 tool calls. No Task/subagents, no git, no LinkedIn/X, no review replies.

## Output

- 3 Georgian + 2 Global → Georgia (honest n/5 if thin).
- Briefs 3–5 sentences. Source URL. Nothing else.
