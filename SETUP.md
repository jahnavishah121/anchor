# Setup

About 45 minutes. You need:
- A **Windows PC that stays on** (Mac should work too but is untested) (the "always-on computer") with the **Claude desktop app** and a Claude plan
  that includes scheduled tasks and connecting folders on your computer.
- **iCloud Drive** on the computer (iCloud for Windows on a PC) and an **iPhone** with the Shortcuts app.
- Optional: Google (Gmail + Calendar) connectors in Claude, for events and invites.

Plans and features change: check Claude's help center for which Claude plans include scheduled tasks and
folder access today. Everything else here is free (Shortcuts).

## 1. Create the folder
1. On the iPhone: Files > iCloud Drive > **Shortcuts** > new folder **`LifeAdmin`** (no space).
2. On the computer, find it:
   - Windows: `C:\Users\<you>\iCloudDrive\iCloud~is~workflow~my~workflows\LifeAdmin`
   - Mac (untested): `~/Library/Mobile Documents/iCloud~is~workflow~my~workflows/Documents/LifeAdmin` (the Mac path has an
     extra `Documents` level; Windows doesn't. Check in Finder: iCloud Drive > Shortcuts > LifeAdmin, then Get Info)
   This path is your `{{PC_FOLDER}}`: you paste it into each scheduled task's prompt. (Optional: note it in your
   own copy of `config/paths.md`; no agent reads that file.)
3. Windows: right-click the folder > **Always keep on this device**, so agents never hit a cloud-only file.

## 2. Copy in the files
- `agents/anchor/CLAUDE.md` → `LifeAdmin/CLAUDE.md`
- Everything in `sample-data/` except its `README.md` (include the hidden `.anchor_state.txt` and the `Daily/`
  folder) → `LifeAdmin/`
- `system/run-rules.md` → `LifeAdmin/system/run-rules.md`, and create an empty `LifeAdmin/Anchor/` folder (Anchor
  writes its run receipts, `runs.log`, there).
- Optional, for the usage log: `system/usage-log-rules.md` → `LifeAdmin/system/usage-log-rules.md`.

## 3. Check the profile
Your settings live in `LifeAdmin/profile.md`, never in `CLAUDE.md` (you don't edit that). For now it's the sample
persona's profile (copied in step 2). Change two lines so the demo runs on your clock: **TIMEZONE** (e.g.
`America/New_York`) and **CRISIS_LINE** (your country's crisis line; 988 is the US one).
**The sample is frozen on Mon 7 Dec**: on a later date its events are past and the first run starts in Low-energy
mode (nothing done for days). That's expected; add a fresh capture (sample-data/README.md) to see a normal run. Its INSTALLED HELPERS list is
empty: Anchor only reads helpers listed there, and never reports one that isn't. You make the full profile yours in
step 6.

## 4. Create Anchor's scheduled task
In the Claude desktop app on the always-on computer:
1. New scheduled task. Name: **Anchor**.
2. Prompt: the text below the `---` line in [agents/anchor/scheduled-task.md](agents/anchor/scheduled-task.md),
   with `{{PC_FOLDER}}` replaced by your path from step 1 (the only edit).
3. Schedule: every 2 hours from ~6 AM to ~10 PM (e.g. `53 5,7,9,11,13,15,17,19,21 * * *`). Make sure the schedule uses
   your time zone (the same one as TIMEZONE in `profile.md`). The last run of the day should start before your quiet hours
   (default 9:30 PM), or that run won't add new questions.
4. Attach the **LifeAdmin** folder. Optional connectors: Gmail and Google Calendar (for events and invites).
5. Turn off notifications for the task (Anchor never needs to ping you).
6. **Run it once now.** When it finishes, open `LifeAdmin/Top10.txt`: it should start with
   `ANCHOR · Updated <today>` and have `== DO NOW ==` and `== UP NEXT ==` sections, built from the sample persona.

If the run can't see the folder: make sure the folder is attached to the task and the Claude app is open.

## 5. See your list: the Top 10 page
Your list lives on one interactive page: each task opens to show what "done" means, why it's there and the work Anchor
already prepared (drafts, links, maps). One tap marks it done, sets it aside, makes it smaller or flags it as wrong;
there's a box to add a thought and a button to ask Anchor for a fresh list. It's a Claude artifact, so it stays
private to you and works on your phone and computer.
1. Open [web/top10.html](web/top10.html) and fill in the settings at the top of its script (search for
   `YOUR SETTINGS`): `ANCHOR_TASK` = your Anchor task's id (ask Claude "what is my Anchor scheduled task's id?"; it
   starts with `trig_`), `TIME_ZONE` = the same as TIMEZONE in `profile.md`, `RUN_HOURS` = the hours from step 4.
2. In a Claude chat, attach the file and say: *"Publish this as an artifact. It keeps its data in the artifact's
   database; its buttons call the Claude Code Remote connector (fire_trigger) and, optionally, Gmail (get_thread)."*
3. Ask Claude for the new artifact's id and put it in `profile.md` as **TOP10_PAGE**.
4. Run Anchor once: the page fills in within a few minutes.
5. On the iPhone: open the page's link in Safari > Share > **Add to Home Screen**. That icon is your list.
If Anchor's run receipt (`Anchor/runs.log`) says `page: skipped`, the scheduled task couldn't reach the page's
tools: check its connectors. No page? Set TOP10_PAGE to `-` and read `Top10.txt` instead.

## 5b. Phone: capture
Follow [phone/shortcuts.md](phone/shortcuts.md): two Shortcuts (double and triple back-tap).
Test: double-tap the back of the phone, say "buy light bulbs", then check the last line of `Tasks_Inbox.txt` on the
computer (iCloud can take a minute). After Anchor's next run it's in the big list, and if it ranks, on your page.
You can also type thoughts into the page's "Add a thought or task" box.

## 6. Make it yours
1. Replace `profile.md` with a copy of `config/profile.md` and fill in every `{{...}}` value (name, time zone, home
   area, expertise, about-me, crisis line). Search it for `{{`: none should be left (write `-` for a row you skip).
   INSTALLED HELPERS stays `(none)` until step 8.
2. Rewrite `Goals.txt` with your own goals (a few lines each; mark each FIRM, LEANING or EXPLORING).
3. Empty the sample files: keep each file's header lines, delete the persona's entries in `Tasks_Inbox.txt`,
   `journal.txt`, `Parking_Lot.txt`, `Idea_Lab.txt`, `Done_Log.txt`, `Events.txt`, `Event_Picks.txt`,
   any sample `*_Todo.txt`, `Goal_Signals.txt`, `Error_Log.txt`, and the `Daily/` notes.
4. Rewrite `Relationships.txt` with your people (or leave just the header: Anchor asks you about people as they come up).
5. Put a line in `Preferences.txt` for anything you never want suggested on its own (e.g. "On request only: health").
6. Delete `.anchor_state.txt` so Anchor starts fresh.
7. Run Anchor once more and look at the list.

## 7. Optional: helpers
Add helpers one at a time from [agents/helpers/](agents/helpers/README.md). Each is its own scheduled task (its
`task.md` says the schedule and what to attach); then list it under INSTALLED HELPERS in `profile.md`. Messaging apps
aren't shipped as helpers: [docs/helper-patterns.md](docs/helper-patterns.md) explains the pattern and why.

## 8. Optional: the build team
See [team/README.md](team/README.md).

## Keep it running
- The computer has to be on, awake and online, with the Claude app open. Set Windows/macOS so it doesn't sleep, set
  Wi-Fi to connect automatically, and start the Claude app and iCloud at login. A restart that waits at a sign-in
  screen stops everything until you're back.
- If the page shows an old list (it says when it was last updated), tap **Refresh list**; if that doesn't help, check that
  the computer is on and iCloud is syncing.
- Say "fix my error log" to Claude in the folder to go through anything you've reported with `bug:`.
