# Privacy notes

This project puts your tasks, journal and summaries of your messages into plain text files. That's what makes it
transparent and easy to fix, and it's also why you should think about where those files live.

- **Where your data goes.** The `LifeAdmin` folder syncs through iCloud. Agent runs read files from your computer into
  your Claude account's sessions. The shipped helpers read only your Claude chats and the web; messaging apps are a
  pattern you'd build yourself (`docs/helper-patterns.md`). Decide what you're comfortable with before turning each on.
- **Other people.** Helper files contain short paraphrases about people you talk to, never their messages. This
  project doesn't record or transcribe other people.
- **The journal is Anchor's only.** Build-team agents never read `journal.txt`, recordings or browsing data
  (it's in every JD). Journal text never appears in `Top10.txt`.
- **No time-tracking.** No agent reports how you spend your time (screen time, browsing, scrolling). Usage logs
  record only how the agents behaved (a misroute, a failure, a fix), never content.
- **Never commit your real folder to a public repo.** If you fork this repo and keep it in the same place as your data,
  the included `.gitignore` blocks the personal files by name; check `git status` before every push anyway.
- **Reporting bugs:** see [SECURITY.md](../SECURITY.md). Use the sample persona to reproduce. Don't paste real lists, journal lines or messages into an issue.
