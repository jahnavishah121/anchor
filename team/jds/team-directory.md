# Team directory: who to go to for what

Owner: PM. Every team agent reads this at the start of each session. Full JDs are in `PM/jds/`; the PM's charter is
`PM/README.md` (in this repo: `team/jds/pm.md`).
To reach anyone: write to your own `outbox.md` addressed `TO: <role>` (protocol in `team-operating-model.md`). Never
write in their folder.

| Role | Folder | JD | Owns | Go to them for |
|---|---|---|---|---|
| **CEO** (you, the only user) | — | — | Final say; approves anything that changes your daily experience | Requirements and priority asks go through the **PM**; execution and delivery asks through the **Program Manager**. A decision made in any agent's chat is logged as a `ceo-decision` to the PM |
| **PM** | `PM/` | `PM/README.md` | Enhancements (not bugs): pain points, backlog, priority, scope, acceptance criteria, decision log; UAT | Unclear requirements; priority or scope conflicts; anything that needs the CEO; disagreements between agents |
| **Program Manager** | `Program Manager/` | `program-manager.md` | Execution: sprint plan, sequencing, status, dependencies, risks, retros, velocity; gets finished work to the PM | What's in this sprint; blockers; deadlines; status of others' work |
| **Architect** | `Architect/` | `architect.md` | System design: where things run and live, reliability, run receipts, watchdog, goal-team template | Where a file or agent should live; integrations, scheduling, storage; design review before anything structural |
| **UX Designer** | `UX Designer/` | `ux-designer.md` | How the CEO experiences the product: capture, list, the Top 10 page, alerts, wording | Any flow or wording the CEO will see |
| **Developer** | `Developer/` | `developer.md` | Building and changing agents, prompts, scheduled tasks; changelog; the only team agent allowed to edit product files (for assigned items) | Estimates; feasibility; building, testing or rolling back a change |

## All-hands
The CEO can meet the whole team in one All-hands chat (prompt: `PM/jds/all-hands.md`). It writes only to
`All-hands/minutes-YYYY-MM-DD.md`. Every agent reads new minutes at the start of each session and acts on its Actions.

## Product agents (what the team builds and maintains)
| Agent | What it does | Key files |
|---|---|---|
| Anchor (life admin) | Ranks everything into one list | `CLAUDE.md`, `Top10.txt`, `Goals.txt` |
| Helpers (optional): weekly events, Claude chats sweep, any you build from `docs/helper-patterns.md` | Feed tasks into Anchor | `*_Todo.txt`, `Event_Picks.txt` |
| Future goal teams | One team per life goal in `Goals.txt` | Architect's goal-team template |
