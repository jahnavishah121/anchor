# Architecture

## Pieces
| Piece | Runs where | Reads | Writes |
|---|---|---|---|
| Back-tap Shortcuts | iPhone | your voice | appends one line to `Tasks_Inbox.txt` or `journal.txt` |
| iCloud Drive | phone ↔ computer | the `LifeAdmin` folder | syncs it both ways |
| Anchor | Claude scheduled task on the always-on computer, every 2 h | everything in the folder; email + calendar (optional); helper files | `Top10.txt`, `Parking_Lot.txt`, its other files, calendar events it creates |
| Helpers | Claude scheduled tasks (+ Claude in Chrome for web apps) | one source each, read-only | one `*_Todo.txt` / `Event_Picks.txt` each |
| Top 10 page | A Claude artifact (phone or computer) | its own database (`list/current`, written by Anchor) | `actions` (done, not today, smaller, wrong, notes, typed captures), read by Anchor next run |
| Build team | Claude chats + optional daily scheduled runs | the team folders, product files | only its own folder (Developer: product files for assigned items) |

## Data flow in one run
1. Stage files from the folder into the run's workspace (`device_stage_files`).
2. Process captures newer than `.anchor_state.txt`: dones → `Done_Log.txt`; tasks → cleaned, split to a first step →
   big list; big ideas → `Idea_Lab.txt` (7-day cooling-off); `bug:` → `Error_Log.txt`.
3. Read journal lines for signals only (energy, things weighing on you, intentions). Never copy journal text out.
4. Fold in helper files, events from email/calendar, the daily person from `Relationships.txt`.
0. Read what you did on the Top 10 page since the last run (its `actions`).
5. Rank the whole big list against `Goals.txt` → `Top10.txt` (3 Do Now + 7 Up Next), and the same list to the page.
6. Research anything a Top 10 task needs (phone number, link, hours) and put it under the task.
7. Write files back with `device_commit_files` and `expectedMtimeMs` (so a line the phone just appended is never
   overwritten), wait, list the folder, check nothing shrank. Append a run receipt.

## Design rules that came from real failures
- **Append-only capture files.** The phone appends; Anchor never rewrites `Tasks_Inbox.txt` or `journal.txt`.
- **Write from a fresh copy, with an mtime guard.** Every commit passes the modification time it staged; if the file
  changed in between, re-stage and redo.
- **Wait ~5 seconds before committing a freshly written file.** Committing immediately sometimes sent the previous
  version.
- **Check sizes after saving.** A run once emptied two files; now every run checks nothing it touched shrank.
- **The page shows the list's own "Updated" time and its age**, and warns when a run looks missed: a stale list must
  never look fresh.
- **Buttons, not chat, for feedback on a task.** Done / not today / smaller / wrong / waiting are one tap each and land
  as data Anchor reads next run. A phone widget came first; it was replaced because a list you can't act on from the
  list itself means re-telling the agent everything somewhere else.
- **One-at-a-time runs.** Several agents starting at once (e.g. after the computer wakes) can cut each other off;
  stagger schedules and give each run a "run started / heartbeat / run done" log so a cut-off run picks up where it stopped.
- **Run receipts.** Each run's last step is one line in `runs.log` (ok / partial / skip / fail). "The scheduler says
  succeeded" only means the task started.
- **The computer is the single point of failure.** Overnight restarts that wait at a sign-in screen, Wi-Fi that
  doesn't reconnect, or Chrome not restarting with the Claude extension all stop the system silently. See SETUP.md
  "Keep it running".
- **Changes made in a live chat drift from the plan.** The Developer diffs live prompts and `CLAUDE.md` daily against
  its last snapshot, so nobody builds on stale text.

## Adding a goal team
A new life goal can get its own team of agents. Pattern: one folder per agent, each writes only its own files, each
writes a small `*_Todo.txt` (or similar) that Anchor folds into the one list. Anchor stays the only thing you look at.
