# The build team: five agents that maintain your agents

Anchor and its helpers are the **product**. This folder is the **team** that keeps the product working and improves
it: five Claude agents with job descriptions, each in its own folder, talking through outboxes. You are the CEO and
the only customer. Optional: the product works without the team. Add the team when you're spending more time fixing
agents than using them.

| Role | Owns | JD |
|---|---|---|
| PM | Pain points, backlog, priorities, acceptance criteria, decision log; accepts work (UAT) | [pm.md](jds/pm.md) |
| Program Manager | Sprint plan, status, dependencies, risks, velocity; gets finished work to the PM | [program-manager.md](jds/program-manager.md) |
| Architect | Where things run and live, reliability, run receipts, templates for new goal teams | [architect.md](jds/architect.md) |
| UX Designer | How you experience the product: capture, the Top 10 page, wording; mockups before builds | [ux-designer.md](jds/ux-designer.md) |
| Developer | Builds, tests and changes agents; the changelog; the only one allowed to edit product files | [developer.md](jds/developer.md) |
| All-hands | One chat where you meet all five at once; writes minutes | [all-hands.md](jds/all-hands.md) |

How it works: [team-operating-model.md](team-operating-model.md) (folders, outbox protocol, sprint flow, CEO decisions)
and [team-directory.md](jds/team-directory.md) (who to go to for what). Usage signals for the PM:
[instrumentation-spec.md](instrumentation-spec.md) and [../system/usage-log-rules.md](../system/usage-log-rules.md).

## Rules that made it work
- **Everyone reads everything; each agent writes only in its own folder.** The one exception: the Developer may edit
  product files for an assigned item, and logs every change with a rollback in its changelog.
- **Outboxes, not shared files.** To ask or hand off, an agent appends to its *own* `outbox.md`, addressed `TO: <role>`.
  Nobody writes in another agent's files, so nobody overwrites anyone.
- **Decisions you make in any chat get logged.** The agent that hears it posts a `ceo-decision` to the PM and reads it
  back to you in one line. The PM keeps one decision log.
- **Mockup before build.** Nothing you will see gets built until you've confirmed a visual mockup.
- **Nothing ships to your daily experience without your OK.** Unattended runs build and test only.
- **Quiet hours.** No questions or asks after your quiet-hours start (default 9:30 PM); they wait for one batched
  morning message.
- **Privacy wall.** Team agents never read your private files (journal, recordings, browsing data, screen time), and never build anything
  that reports how you spend your time.

## Setting it up
1. Create one folder per role inside your LifeAdmin folder: `PM/`, `Program Manager/`, `Architect/`, `UX Designer/`,
   `Developer/`, `All-hands/`. Put the JDs (`team/jds/`) in `PM/jds/` (the paths in the JDs assume that layout), and
   copy each role's starter `work-log.md` and `outbox.md` from `team/workspace/<role>/` into its folder.
2. Replace the placeholders in each JD: `{{PC_FOLDER}}`, `{{QUIET_HOURS_START}}` and `{{BUILD_MINUTES_PER_DAY}}` (same
   values as your `profile.md`), `{{YOUR_MONEY_RULE}}` (e.g. "no paid tools without asking"), `{{OUT_OF_SCOPE}}`.
3. Start one Claude chat per role with: "Read PM/jds/<role>.md. That is your job description. Start." (PM: `PM/README.md`.)
4. Optional: one scheduled task per role for an unattended daily run (build and test only; nothing applied), staggered
   so they don't overlap. Prompt pattern in [daily-run-prompt.md](daily-run-prompt.md): replace `{{ROLE}}` with the role's
   name (e.g. `Developer`) and `{{role-file}}` with its JD file name (e.g. `developer`).
