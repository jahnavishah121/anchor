# Anchor ⚓

**Tell your phone what's on your mind. Every two hours, an AI agent turns it into the ten things that matter most
today, ranked against your life goals, with the legwork already done.**

No app to learn, no planner to keep up, no notifications. You capture things the moment they come to you; you look at
one page when you're ready.

> Built for anyone who freezes when life gets overwhelming: when too much is out of your control, plans stop
> turning into action. Anchor keeps the next small step in front of you.

**Try it:** [Demo](https://claude.ai/artifact/MHsoafkdCb9cM3g9FRyF2P) (made-up tasks; also in `demo/index.html`) · **Set it up:** about 30 minutes, below.

---

## What you'll get

One page on your phone with your **Top 10**:

- **Today**: anything happening at a set time today (a call, an event), at the top.
- **Do now**: three small tasks, 15 minutes or less each.
- **Up next**: seven more.

Tap any task and it opens to show:
- **Done means**: what "good enough" looks like, so you know when to stop.
- **Why it's here**: where it came from (your voice note, an email, a goal).
- **Already prepared**: the draft message, the link, the form, the map. What's left is yours: approve, send or show up.

Then one tap: **Done** · **Make it smaller** · **Not today** · **Waiting on someone** · **Never again** ·
**This is wrong** · **Tell Anchor** (a note). Anchor picks it up on its next run.

Every two hours the list refreshes (or tap **Refresh list**). Nothing is ever sent, posted or booked for you: Anchor
stops at the draft.

## What goes in

| Input | How | How often |
|---|---|---|
| **Your life goals** | A short text file. Mark each goal FIRM, LEANING or EXPLORING | Once, then Anchor suggests updates monthly |
| **Tasks** | Double-tap the back of your iPhone and say it, or type it on the page | Whenever something comes up |
| **Journal thoughts** | Triple-tap and say it | Whenever you like. Anchor reads them for energy and intentions (never quotes them) and they help reshape your goals over time |
| **Your people** | A short list: who matters and how often you want to reach out | Once; Anchor asks about new names with one-tap questions |
| **Email + calendar** (optional) | Connect Gmail and Google Calendar in Claude | Automatic: invites, sign-ups and deadlines land on your list |
| **Quick questions** | One-tap answers on the page ("How was the meetup?", "Who is Sam to you?") | Now and then, so the list learns what helps you |

Things you can say with a double-tap:
- `call the plumber about the leak` (a task)
- `done: call the plumber` (crossed off)
- `urgent: pick up the parcel before 6` (straight to the top)
- `bug: the list had yesterday's event` (Anchor logs its own mistake)

## How the ten get picked

Everything you capture goes into one big list first. Each run, Anchor ranks the **whole** list against your goals:
hard deadlines first, then fit with your goals, then things you keep mentioning, then size. Big tasks are cut into a
first small step. New big ideas wait a week before they can take a slot, so the shiny thing doesn't push out what
matters. On a heavy day it shows fewer, smaller things.

## Set it up (about 30 minutes)

**You need:** a Windows PC that stays on (Mac should work, untested), the Claude desktop app on a plan with scheduled
tasks, iCloud Drive on the PC, and an iPhone.

1. **Make the folder.** iPhone: Files > iCloud Drive > Shortcuts > new folder `LifeAdmin`. On the PC it appears under
   `iCloudDrive\iCloud~is~workflow~my~workflows\LifeAdmin`. Copy in `agents/anchor/CLAUDE.md`, `config/profile.md`
   (as `profile.md`) and everything in `sample-data/`.
2. **Fill in `profile.md`**: your name, time zone, area, and your country's crisis line. Then write your goals in
   `Goals.txt` (a few lines is plenty).
3. **Create Anchor.** In the Claude desktop app: new scheduled task, every 2 hours from ~6 AM to ~10 PM, prompt from
   [agents/anchor/scheduled-task.md](agents/anchor/scheduled-task.md), with the folder attached. Run it once.
4. **Publish your page.** Fill in the 3 settings at the top of [web/top10.html](web/top10.html), then in a Claude
   chat attach it and say *"Publish this as an artifact."* Put its id in `profile.md` as `TOP10_PAGE`, and on your
   iPhone open the link in Safari > Share > **Add to Home Screen**.
5. **Set up the back-tap.** Two Shortcuts, two minutes: [phone/shortcuts.md](phone/shortcuts.md).

Every click, plus fixes for common snags: **[SETUP.md](SETUP.md)**.
Want to see it work first? Skip step 2: the sample data is a made-up person, so your first run shows a full list.

## What to expect

- **First run:** a list built from your goals and whatever you've captured. It will be a bit generic.
- **First week:** it learns from what you tap (done, smaller, not today, never again) and from your one-tap answers.
  Tell it when it's wrong: `bug:` or **This is wrong**. Fixes are logged, not forgotten.
- **After that:** fewer things fall through the cracks, and the list starts to feel like yours.

Good to know:
- Your computer has to stay on and online for the runs to happen. If it's off, the page says the list may be out of
  date.
- Everything lives in plain text files in your own iCloud folder. You can read and edit all of it.
  [docs/privacy.md](docs/privacy.md) explains what goes where.

## Feedback

This is a young project with one very happy user so far. If you try it, I'd love to hear what worked and what broke:
open an issue ([CONTRIBUTING.md](CONTRIBUTING.md)) or connect with me on LinkedIn. Please never paste real personal
data into an issue.

Built by Jahnavi Shah with Claude · MIT License ([LICENSE](LICENSE))
