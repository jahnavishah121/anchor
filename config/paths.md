# Paths: where your Anchor folder lives

Every prompt in this repo that needs your folder uses the placeholder `{{PC_FOLDER}}`. Fill it in **once per scheduled
task prompt** (Anchor and each helper you install) with the value you write here. Nothing else in the repo contains a
path.

| Name | Your value | Example |
|---|---|---|
| PC_FOLDER | {{PC_FOLDER}} | `C:\Users\<you>\iCloudDrive\iCloud~is~workflow~my~workflows\LifeAdmin` |
| PHONE_FOLDER | {{PHONE_FOLDER}} | `iCloud Drive > Shortcuts > LifeAdmin` (the same folder, as the iPhone Files app shows it) |
| ANCHOR_TASK_ID | {{ANCHOR_TASK_ID}} | `trig_...`: your Anchor scheduled task's id. Goes in the Top 10 page's settings (powers its Refresh button). Ask Claude "what is my Anchor scheduled task's id?" |

Why the odd Windows path: iCloud for Windows shows the iPhone's "Shortcuts" iCloud folder as
`iCloud~is~workflow~my~workflows`. Putting your folder there is what lets the Shortcuts app on the phone and Claude on
the computer read and write the same files. SETUP.md step 1 walks through it.

Mac: the same folder is under `~/Library/Mobile Documents/iCloud~is~workflow~my~workflows/Documents/` (not yet tested
by the maintainer; please open an issue if it differs).
