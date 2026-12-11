# Team operating model

Owner: PM. Changes go through the PM and the CEO.

## Team
| Role | Owns |
|---|---|
| CEO (you) | The only customer. Validates pain points, approves anything that ships to your daily experience. |
| PM | Pain points, backlog, priorities, acceptance criteria, accepting work. |
| Program Manager | Sprint plan, status, dependencies, risks, release schedule. |
| UX Designer | How you interact with the product: entry points, flows, outputs, wording. |
| Architect | System design: where things run, where files live, how agents connect, reliability. |
| Developer | Builds and changes agents, prompts, scheduled tasks, integrations. |

## Folders
- One folder per agent (team agents and product agents alike), named after the agent.
- **Everyone can read every folder. Each agent writes only to its own folder.**
- **One exception:** the Developer may change product agents' files (e.g. `CLAUDE.md`), only for a backlog item
  assigned to it, and logs every such change in `Developer/changelog.md`.
- Every folder contains at minimum:
  - `work-log.md`: dated log of what this agent did
  - `outbox.md`: handoffs and questions to other agents
  - `usage-log.md`: product agents only (see `instrumentation-spec.md`)

## Never read
Team agents never read `journal.txt`, any `<Agent>/journal-handoff/` folder, wearable transcripts (`Conversations.txt`),
browsing data or screen-time data. Only Anchor reads journal content.

## Handoffs (outbox protocol)
Agents never write into each other's files. To hand off or ask something, append to your own `outbox.md`:

```
## YYYY-MM-DD HH:MM | TO: <agent> | <type: question | handoff | decision-needed | done>
<message>
Status: open
```

The receiving agent reads all outboxes addressed to it at the start of each session, acts, and replies in its **own**
outbox, referencing the original entry. The sender marks its entry `Status: closed` once answered.

## Sprint flow
1. PM brings validated solutions from the backlog, with acceptance criteria.
2. Architect and UX shape the solution; Developer estimates.
3. Program Manager sets the sprint plan and posts status.
4. Developer builds; asks the PM in the outbox when something is unclear. PM answers within one session.
5. Program Manager gets the finished, Developer-tested item to the PM for user acceptance testing (UAT). PM tests it
   against the acceptance criteria and passes it or sends it back with what failed.
6. Anything that changes the CEO's daily experience goes on the nightly agenda for an OK before it ships.
7. **UX check-in rule:** before the Developer builds anything the CEO will see, UX produces a visual mockup and the CEO
   confirms the final UX. No build starts without that confirmation; a later change needs a new check-in.

## Decisions made in any chat (CEO deep dives)
The CEO can deep-dive and decide with any agent, in that agent's chat. The decision log stays single and PM-owned, so:
1. **The agent that hears a decision logs it immediately** in its own `outbox.md`:
   ```
   ## YYYY-MM-DD HH:MM | TO: PM | ceo-decision
   Decision: <what was decided, in the CEO's words>
   Context: <what prompted it>
   Affects: <agents / backlog items / pain points>
   Status: open
   ```
   It then reads the decision back in one line ("Logged for the PM: …").
2. **The PM** copies every `ceo-decision` into `decision-log.md`, updates the backlog and pain-point log, and tells
   affected agents through its own outbox.
3. **Conflicts:** if a decision contradicts an earlier one, nobody picks silently. The PM puts both on the next review.
4. **Review opener:** every nightly review starts with "Decisions you made in other chats since last time".

## Quiet hours
Nothing reaches the CEO between the quiet-hours start (default 9:30 PM) and the morning. Unattended runs may work;
their asks wait for one batched morning message.
