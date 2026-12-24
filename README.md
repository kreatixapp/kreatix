# Kreatix

Kreatix is a social media scheduler for people who run many accounts and want to run them like one. This plugin connects Claude to your Kreatix account and adds three skills, so you can plan, schedule and check posts by asking.

One video goes to every Instagram, TikTok, YouTube, Facebook, X, LinkedIn, Pinterest, Bluesky, Threads, Telegram, Discord, Mastodon, Slack, Dev.to, Hashnode and WordPress account you connected, each with its own caption and its own platform choices.

## What you can ask

> "Here is our new video. The goal is to bring people to the shirt page before the weekend. Put it on all our pages on Friday at 18:00."

> "Plan next week from these five topics, one video a day."

> "How did our pages do in the last 7 days?"

## The three skills

| Skill | What Claude does with it |
|---|---|
| [Schedule everywhere](skills/schedule-everywhere/SKILL.md) | Takes one video and a goal, writes a caption for each platform within its limits, and schedules the video on the accounts you pick. |
| [Weekly plan](skills/weekly-plan/SKILL.md) | Plans a week of short videos from your list of topics, picks days and times, and schedules the ones that already have a video. |
| [Post report](skills/post-report/SKILL.md) | Reads the numbers of a period and writes a short report from them. |

In all three, Claude shows its plan and waits for your yes before anything is scheduled, and reports only numbers that Kreatix returned.

## What the plugin contains

- A connection to the Kreatix server, which Kreatix runs. You sign in with your Kreatix account in the browser and press Allow.
- Three skills, written as plain text.

Nothing runs on your computer. There is no code to build and no program to start.

## What is sent, and when

- When you ask about your accounts, posts or numbers, Claude asks Kreatix, and Kreatix answers with the data of your own account.
- When you say yes to a plan, Claude sends Kreatix the link of the video, the captions, the times and the chosen accounts. Kreatix publishes the posts at those times.
- Nothing is scheduled, moved or cancelled without your yes.
- You can end the connection at any time on the [agent page](https://kreatix.cc/settings/agent) of your Kreatix account. It stops working at once.

## Good to know

- The video can be one that is already in your Kreatix library, a public direct link to a video file (a Google Drive or Dropbox share link works too), or a link to one of your own TikTok videos. YouTube, Instagram and Facebook post links are not imported.
- A post to a TikTok account needs your privacy choice and your agreement to TikTok's Music Usage Confirmation. The skills ask you; they do not choose for you.
- One connection schedules up to 100 posts an hour, where each account counts as one post.
- Numbers cover Instagram, Facebook, TikTok, YouTube and Pinterest.
- Scheduling needs an active Kreatix plan, the same as scheduling in the app.

## Examples

One sample run per skill, with made-up accounts and numbers: [schedule everywhere](examples/schedule-everywhere.md), [weekly plan](examples/weekly-plan.md), [post report](examples/post-report.md).

## Help

- [Kreatix with Claude, step by step](https://kreatix.cc/ai-agents/claude/)
- [Kreatix in Claude Code and other coding tools](https://kreatix.cc/ai-agents/claude-code/)
- [Privacy](https://kreatix.cc/privacy/) and [terms](https://kreatix.cc/terms/)
- Questions: support@kreatix.cc

## License

[MIT](LICENSE)
