---
name: news-to-social
description: Cheap every-two-hours briefing: 5 stories (3 Georgian, 2 Global → Georgia) to Notion and Slack. Use when running News-to-Social. Do not spawn subagents.
---

# News-to-Social

Follow `.cursor/automations/news-to-social.md`. Token budget is part of the spec.

## Cheap path

1. Skip-check Notion + Slack (limit 8). If this slot exists, handle review replies and stop.
2. Two web searches. Fetch only the 5 URLs you will brief.
3. One Notion page, then one Slack digest. Stop.
4. ≤ 16 tool calls. No Task/subagents, no git, no extra file reads.

## Output

- 3 Georgian + 2 Global → Georgia (honest n/5 if thin).
- Briefs 3–5 sentences. LinkedIn 50–90 words. X ≤ 240 characters.
- Do not publish.
