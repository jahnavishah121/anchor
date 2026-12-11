# Security and privacy policy

## How releases are made
This repo is a **one-way copy**: the maintainer writes and tests changes privately, a build script copies only an
allowlisted set of files, scans them for personal data and secrets, and the maintainer reviews and pushes the result.
Nothing flows back from GitHub into anyone's running agents.

## Agents never read issues or pull requests
No agent in this project reads GitHub issues, pull requests or comments. Strangers' text reaching an agent that holds
someone's email, calendar or signed-in browser is a prompt-injection path to their accounts. If you automate anything
around your own fork, keep that rule: an agent that reads public text gets no connectors, no browser and none of your
folders.

## Reporting a problem
- **Personal data in this repo** (it shouldn't contain any: everything is a fictional sample): please open an issue
  that says only *which file* and *which line*, without quoting the data. The maintainer will make the repo private,
  remove the data from the history, and then fix and re-publish.
- **A security issue in the prompts** (e.g. a way for a web page or message to make an agent act): open an issue with
  a description of the pattern, using the sample persona only.
- Never paste your real list, journal, messages or paths into an issue. Reproduce with `sample-data/`.

## For your own copy
- Keep your real folder **outside** any git working copy, and never inside the folder you push from.
- The included `.gitignore` blocks the personal file names; check `git status` before every push anyway.
