# Profile: the one place your personal settings live

Copy this file into your Anchor folder as `profile.md` and fill in the values on the right. Anchor and the helpers
read it at the start of every run, so you never edit their prompts to change these. Keep it short: it is settings,
not a diary. Don't put passwords, account numbers or anything you wouldn't want an agent to read.

| Setting | Value | Notes |
|---|---|---|
| OWNER_NAME | {{OWNER_NAME}} | How Anchor refers to you. A first name is enough. |
| TIMEZONE | {{TIMEZONE}} | IANA name, e.g. `America/Los_Angeles`. |
| QUIET_HOURS_START | 9:30 PM | After this, runs add nothing new for you to answer or approve. |
| QUIET_HOURS_END | 9:00 AM | |
| HOME_AREA | {{HOME_AREA}} | A city or neighbourhood, for local events. Not a street address. |
| EVENT_RADIUS_MILES | 20 | |
| CRISIS_LINE | {{CRISIS_LINE}} | Shown only if the journal suggests you may be in danger. Your country's crisis line (US: `988`). |
| YOUR_EXPERTISE | {{YOUR_EXPERTISE}} | One line, e.g. "product design". Used to pick professional events and to size tasks. |
| ABOUT_ME | {{ABOUT_ME}} | One line, or `-` if nothing: interests, diet or access needs that affect which events suit you. |
| TOP10_PAGE | {{TOP10_PAGE}} | The id of your published Top 10 page (SETUP.md step 5), or `-` for no page (you read `Top10.txt` instead). |
| BUILD_MINUTES_PER_DAY | 30 | Only if you run the build team: how much of your time a day it may ask for. |

## Installed helpers
List only the helpers you have set up as scheduled tasks (one per line). **A helper that is not listed is simply not
read: it is never a failure and never becomes a "fix it" task.** Anchor itself and Gmail/Calendar (if you connected
them) don't need listing.

```
INSTALLED HELPERS:
(none)
```
When you set one up, replace `(none)` with lines like these:
`- claude-chats (writes Claude_Todo.txt)` · `- weekly-events (writes Event_Picks.txt)`
If you build a helper of your own from `docs/helper-patterns.md`, add it here with the file it writes, e.g.
`- whatsapp (writes WhatsApp_Todo.txt)`.

## Goal tags
Your goals themselves live in `Goals.txt`. The tags Anchor may use on tasks are the goal names there plus these
built-ins: `[People]`, `[Admin]`, `[Learning]`.
