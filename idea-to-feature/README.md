# Idea to feature

Catch an idea, rank it against your goals, find the pain point behind it, turn it into a persona and jobs to be done, then have Claude build it into the same page.

## What is here
- `index.html` the whole app, every module: Top 10, Agenda, Backlog, Discovery, Demos, AI actions, Shopping, Comments to answer, Mornings, Upskill, Approach, Paraphrase, Personas, a second list, Build this and the tour, and Share (who would care about something you want to share). Your own data starts empty apart from the made-up starter.
- `kb/Goals.txt`, `kb/Relationships.txt` made-up files the page reads.
- `BUILD_PROMPT.md` what to tell Claude to set it up, and the rules it follows when you press Build this.
- `DATA.md` what the page stores.
- `sample-data.json` made-up starting data.
- `RUN_PROMPT.md` what the scheduled run does to your list.

## What you need
A Claude account with artifacts. No server, no API key.

## Set it up
0. Download this folder to your computer.
1. Attach all the files in this folder, the two in `kb` included, to a new chat with Claude.
2. Paste the first prompt in `BUILD_PROMPT.md`, then the second, which turns on the runs.
3. Open the artifact, allow it the permissions it asks for, add an idea on the Backlog page and press "I am ready for discovery", then "Work out the real ask", answer, "Use my answers", and "Build this" on the ready item.

