# Contributing

Thanks for helping. This is a personal project shared as templates, so the bar is: does the change make Anchor more
trustworthy or easier to set up, without adding things the user has to remember?

## Before you open an issue or PR
- **No real personal data.** Reproduce with the files in `sample-data/` (or your own made-up ones). Never paste a real
  list, journal line, message, email, name, phone number or file path.
- Say which piece it's about: Anchor (`agents/anchor/`), a helper, the Top 10 page, the Shortcuts, the team model, or setup docs.

## Changing prompts
- Keep `Top10.txt`'s format and the page's `list/current` fields (in `agents/anchor/CLAUDE.md`, "Top 10 page") in step.
  If you change one, change `web/top10.html` and the sample `Top10.txt` in the same PR.
- Keep the hard rules: append-only capture files; no notifications; no reports on how the user spends their time;
  journal content never leaves Anchor; helpers are read-only on their source.
- Anything user-specific goes in `config/profile.md` (settings) or a `{{...}}` placeholder in a scheduled-task prompt
  (only the folder path). Never in `CLAUDE.md`.
- Say what you tested: which run, on which sample files, and what `Top10.txt` looked like after.

## How changes reach the repo
Releases only: the maintainer reviews issues and PRs by hand and publishes a new scanned release. No agent reads
issues or PRs (see [SECURITY.md](SECURITY.md)), so please write them for a person.

## Style
Plain words, short sentences, no hype. Times and examples are defaults, not requirements.

## Code of conduct
Be kind and specific. Disagreements about design are welcome; personal remarks aren't.
