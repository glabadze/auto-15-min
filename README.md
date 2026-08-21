# auto-15-min

15-minute time log: Slack check-ins → daily Notion page.

## Slack notifications (read this)

Check-ins from **this Cloud Agent** are posted **as you**. Slack never notifies you of your own messages — not `#time-log`, not a DM, not `@yourself`. That is why the channel looks silent on your phone.

This agent **cannot** install a bot or post as anyone else. Phone alerts only start after **you** save a Cursor Automation so the **Cursor Slack app** sends the question:

1. Connect Slack: https://www.cursor.com/dashboard/integrations
2. In `#time-log` type `/invite @Cursor` (the Cursor bot must be a member; today the only member is you)
3. Create the automation at https://cursor.com/automations — paste [`.cursor/automations/tbilisi-15-min-time-log.md`](.cursor/automations/tbilisi-15-min-time-log.md), tools **Post Slack**, **Read Slack**, **Notion**, channel **`#time-log`**, timezone **Asia/Tbilisi**

Until then: keep `#time-log` open, or set `/remind me every 15 minutes What did you do in the last 15 minutes?` in Slack yourself.

## Loop

- **When:** every 15 minutes, **10:00–23:00 Tbilisi** (UTC+4; Georgia has no DST). UTC cron: `0,15,30,45 6-19 * * *` (skip 19:15/19:30/19:45 UTC).
- **Slack (private):** `#time-log` (`C0BR7VC113R`)
- **Notion:** [Time Log](https://app.notion.com/p/3c258e8f48088166bafbd5747efcbc84) — one child page per day

Each run:

1. Read the last Slack reply after the previous *What did you do in the last 15 minutes?* prompt.
2. Write it on that day’s Notion page in the matching 15-minute slot. Create the daily page if needed.
3. Skip empty replies. Never guess.
4. Rewrite **Summary** from all filled slots.
5. After the **23:00** slot (or the last reply of the day), turn Summary into a full wrap-up.
6. Post: `What did you do in the last 15 minutes?` plus the current Tbilisi slot.

## Finish in Cursor Automations editor

This Cloud Agent cannot save a durable Automation. To keep the loop after this conversation:

1. Open [cursor.com/automations](https://cursor.com/automations) (or Agents Window → Automations).
2. Confirm Slack is connected: [Integrations](https://www.cursor.com/dashboard/integrations).
3. Select private channel **`#time-log`**. Invite `@Cursor` with `/invite @Cursor` if the picker does not list it.
4. Set timezone to **Asia/Tbilisi** if a picker is shown; otherwise use the UTC cron above.
5. Paste the prompt from [`.cursor/automations/tbilisi-15-min-time-log.md`](.cursor/automations/tbilisi-15-min-time-log.md).
6. Tools: Post to Slack, Read Slack, Notion.

Until that is saved, this agent runs the same loop on a conversation timer.
