# Usage-log rules (shared by every product agent)

Implements `team/instrumentation-spec.md`. Every product agent's instructions point to this file instead of copying it,
so a rule change is one edit here. Put it in your Anchor folder as `system/usage-log-rules.md`.

## Your log file
- Append to `usage-log.md` in YOUR folder (the path is in your own instructions). Create it if missing, with this header line:
  `# usage-log: <agent>. Append-only. Format: YYYY-MM-DD HH:MM | <agent> | <event> | <detail>`
- One line per event:
  `YYYY-MM-DD HH:MM | <agent> | <event> | <detail>`
  - Time: your local time zone, 24-hour clock.
  - `<agent>`: your agent name exactly as given in your instructions.
  - `<detail>`: one line, at most 20 words, paraphrased. No `|` characters.
- APPEND ONLY. Never edit or delete existing lines. Stage the file, add your lines at the end, commit with expectedMtimeMs. If the commit is rejected, stage again and re-append (never write from an old copy).
- Write your log lines at the END of your run, after your main outputs are saved. A logging failure must never block or undo your real work: if the log can't be written after one retry, carry on and say so in your final summary.

## Which events to log
| Event | When | Who logs it |
|---|---|---|
| `session` | The user opens a LIVE conversation with you (not a scheduled run). Detail: what they came for. | Any agent in a live chat |
| `misroute` | The user gives you something that belongs to another agent. Detail: what, and which agent it belongs to. | Any agent in a live chat |
| `repeat` | The user re-explains context they already gave you before. Detail: what had to be repeated. | Any agent in a live chat |
| `correction` | The user corrects your output or overrides your suggestion (incl. a `bug:` capture, a removed task, "that's wrong"). Detail: what was corrected. | Any agent |
| `fix` | The user spends time fixing, re-prompting or debugging you (e.g. "fix my error log", re-sign-in requests). Detail: what, and rough minutes if known. | Any agent in a live chat |
| `fail` | Your run fails, partly fails, or produces nothing it should have (signed out, CAPTCHA, file locked, tool missing, cut off). Detail: what failed and why. | Every agent, every run that has a problem |
| `drop` | A task, follow-up or capture rolls over 3+ days or falls off. Detail: the task in a few words, and days rolled. | Anchor only |
| `goal` | Something moves a goal forward (a done task with a goal tag, a milestone). Detail: `[GoalTag]` + what got done. | Anchor (from `done:` captures). Other goal teams: at most ONE `goal` line per run, with counts |
| `wish` | The user says "I wish it could…", "it would be nice if…". Detail: the wish, paraphrased. | Any agent in a live chat |
| `quote` | The user says something notable about the experience, good or bad. Detail: their words, at most 15 words. | Any agent in a live chat |

Scheduled runs with no problem write NOTHING here (each run's receipt goes in its own `runs.log`, see CLAUDE.md).

## Never log (hard rules)
- Anything about how the user spends their time outside the agents: browsing, scrolling, screen time, idle time, when they were online.
- Content of journal entries, wearable transcripts, WhatsApp/LinkedIn/Slack/email messages or Claude chats. Paraphrase the EVENT, never the content.
- Health or medical details, money details, other people's private matters.
- Names of third parties beyond a first name when the event can't be understood without it.

## Examples
```
2026-12-05 08:25 | Anchor | correction | dentist reminder was for today, not Tuesday
2026-12-05 09:53 | Anchor | goal | [People] daily call-or-text done
2026-12-05 09:53 | Anchor | drop | "Read the volunteer sign-up page" rolled 4 days in Top 10
2026-12-05 16:41 | Weekly events | fail | web search unavailable; no Event_Picks written
2026-12-05 21:10 | Anchor | session | came to run "fix my error log"
2026-12-05 21:12 | Anchor | wish | wishes the list showed when it was last updated
```
