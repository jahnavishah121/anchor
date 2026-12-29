# Set up
> Publish the attached index.html as a private artifact with these capabilities: db, sample, comments, downloads, assets, microphone. If you have the Gmail and Google Calendar connectors, add mcp with Gmail (get_thread, search_threads) and Google Calendar (list_events). Publish BUILD_PROMPT.md beside it as kb/Instructions.txt, and Goals.txt and Relationships.txt beside it as kb/Goals.txt and kb/Relationships.txt. Then write sample-data.json to its database: each key is a document path and its value is the document. In list/current, set updatedIso to the time now and updated to today's date.

# Turn on the runs
Send this second, in the same chat:
> Create a scheduled task with cron `CRON_TZ=America/Los_Angeles 53 5-21/2 * * *` and the whole of RUN_PROMPT.md as its prompt, with ARTIFACT_URL replaced by the link of the page you just published. Then, in index.html, replace YOUR_TASK_ID with the new task's id and publish the page again, adding the mcp capability for the server "Claude Code Remote", tool fire_trigger.

The page shows run times in Pacific time, so the task uses it too. Set the task to approve its own actions, or each run will wait for you.

Edit `kb/Goals.txt` first if you want the backlog ranked against your own goals, one per line.

# Rules for Build this
Wherever the page says ANCHOR'S INSTRUCTIONS, it means these rules (kb/Instructions.txt).

1. Check first. If the idea can't be built, or needs the owner to do something alongside, build nothing, say so and wait.
2. Keep personal data out of the page code. It belongs in the database.
3. Remove nothing that works today.
4. Mark every new element with data-build="<build id>".
5. Add one line per new feature to the feature list, and one tour step per feature.
6. Set `built` on the backlog item, then say what was and was not built.
