# Phone capture: back-tap Shortcuts (iPhone)

Two Shortcuts. Capture is "tap the back of the phone and talk"; looking is "open the Top 10 page".

> These steps use standard iOS Shortcuts actions. Menu names can differ slightly between iOS versions.

## 0. The folder
In the Files app: iCloud Drive > Shortcuts > create a folder named `LifeAdmin` (no space). On Windows with iCloud for
Windows this is `C:\Users\<you>\iCloudDrive\iCloud~is~workflow~my~workflows\LifeAdmin`; on a Mac it's
`~/Library/Mobile Documents/iCloud~is~workflow~my~workflows/Documents/LifeAdmin`. Copy the files from `sample-data/`
into it (SETUP.md step 2 says exactly which).

## 1. "Capture task" (double back-tap)
In the Shortcuts app, tap **+** and add these actions:
1. **Dictate Text** (Language: yours; Stop Listening: After Pause).
2. **Current Date**.
3. **Format Date**: Date Format **Custom**, format string `MMM d, yyyy 'at' h:mm a` (gives `Nov 29, 2026 at 3:22 PM`).
4. **Text**: `[` *Formatted Date* `] ` *Dictated Text* (one line; insert the two variables from the previous actions).
5. **Append to Text File** (in older iOS: **Append to File**): File = `Shortcuts/LifeAdmin/Tasks_Inbox.txt`,
   Make New Line **on**, text = the Text from step 4.
6. Optional: **Show Notification** "Captured" so you know it worked.
Name it **Capture task**.

## 2. "Capture journal" (triple back-tap)
Duplicate "Capture task", rename it **Capture journal**, and change step 5's file to `Shortcuts/LifeAdmin/journal.txt`.

## 3. Back Tap
Settings > Accessibility > Touch > **Back Tap**:
- **Double Tap** → Capture task
- **Triple Tap** → Capture journal

Things you can say:
- A task: "call the plumber about the leak"
- Done: "done: call the plumber" (Anchor matches it to the list)
- Urgent: "urgent: pick up the dry cleaning before 6" (goes to Do Now #1 on the next run)
- An answer to a Quick Q on your list: "Sam: B"
- A bug: "bug: the list had yesterday's event"

## 4. Seeing the list
Your list is on the Top 10 page (SETUP.md step 5): add it to your home screen from Safari (Share > Add to Home
Screen). Its "Add a thought or task" box is a second way to capture when you'd rather type.

## Troubleshooting
- The page shows an old list: tap Refresh list; if a capture still doesn't show up, open the Files app > the
  LifeAdmin folder once (forces iCloud to sync) and check iCloud on the computer is syncing.
- Captures don't reach the computer: check iCloud Drive is on for Shortcuts, and that the always-on computer's iCloud
  client is running and up to date.
