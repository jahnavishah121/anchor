# Instrumentation spec: how the PM sees the product being used

Owner: PM. Every agent and orchestrator must follow this. The developer builds it into each agent's instructions.

## Why
The PM can't watch sessions live. The PM only sees what agents write down. So every agent logs its own usage in a standard format, in its own folder, and the PM reads all logs before each nightly review.

## The file
Each agent keeps `usage-log.md` in its own folder. Append-only. One line per notable event:

```
YYYY-MM-DD HH:MM | <agent> | <event> | <one-line detail>
```

## Events to log
| Event | Log it when | What it tells the PM |
|---|---|---|
| `session` | A session starts (note what the CEO came for) | Which agents the CEO actually uses, and for what |
| `misroute` | The CEO gives this agent something that belongs to another agent | Crossovers: the #1 v1 pain point |
| `repeat` | The CEO has to re-explain context they already gave | Memory or handoff gaps |
| `correction` | The CEO corrects the agent's output or overrides a suggestion | Quality and trust gaps |
| `fix` | The CEO spends time fixing, re-prompting or debugging the agent itself | **Management time** (north star 1) |
| `fail` | A scheduled run fails, partly fails, or produces nothing | Reliability (e.g. the computer was off) |
| `drop` | A task, follow-up or capture falls off or rolls over 3+ days | Anchor's core promise |
| `goal` | Something moves a goal forward (task done, milestone hit) | Goal progress (north star 2) |
| `wish` | The CEO says "I wish it could…" or "it would be nice if…" | Backlog ideas straight from the customer |
| `quote` | The CEO says something notable about the experience, good or bad | Sentiment, in the CEO's words |

## Do not log
- How the CEO spends their time outside the agents (browsing, scrolling, idle time). Hard rule.
- Content of journal entries or wearable transcripts. The PM never uses these as a signal; they belong to other agents' jobs.

## Bugs are separate
Agent mistakes go to `Error_Log.txt` (error-log process: Developer fixes, Program Manager schedules). The PM does not use it. `usage-log.md` is for enhancement signals: misroutes, repeats, fix time, drops, goal progress and wishes.

## How the PM uses it
- **Management time** = count and duration of `fix` + `repeat` + `misroute` events per day. Should trend down.
- **Goal progress** = `goal` events grouped by goal, weekly.
- **Pain points** = clusters of `misroute`, `repeat`, `correction`, `fail`, `drop` events → entries in `pain-point-log.md`.
- **Opportunities** = `wish` events, plus goals with no `goal` events in 2 weeks (a goal the product isn't serving yet).
- **Experience check** = the nightly pulse question, tracked over time in `work-log.md`.
