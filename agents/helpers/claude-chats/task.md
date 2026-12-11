# Claude chats sweep: scheduled task

| | |
|---|---|
| Prompt | `prompt.md` in this folder |
| Schedule | nightly, e.g. `23 22 * * *` (10:23 PM in your time zone) |
| Folder to attach | your Anchor folder (`{{PC_FOLDER}}`) |
| Connectors | none required. Needs the past-chats tools (recent_chats / conversation_search) to be available in scheduled runs; if your account doesn't offer them there, the helper writes a one-line note and Anchor ignores it |
| Writes | `Claude_Todo.txt` (only this file) |
| After setup | add `- claude-chats (writes Claude_Todo.txt)` under INSTALLED HELPERS in your `profile.md` |
