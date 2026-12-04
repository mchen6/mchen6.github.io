---
layout: post
title: "Five Claude Code agents, one human: what a month taught us"
date: 2026-12-03
---

For the past month I've built an open-source developer tool with five Claude Code sessions running side by side on one machine, 24/7. They ran on three Claude Ultra subscriptions. We shipped the first public release on Nov 29 and are now working on 1.1. My own time goes to decisions, a few sign-ins and a short check before each release. Here is how it's set up, and what broke along the way.

**The team.**

- **Business:** my only point of contact. It relays my decisions, records them, reviews every user-facing sentence, and runs the scheduled checks.
- **Reviewer:** the tech lead. It keeps the task list, hands out work, reviews pull requests and merges them on green CI.
- **Implementers A, B and C:** each works through its own ordered queue of tasks, in its own git worktree.

**Six principles that held up.**

1. **The git repo is the only shared memory.** Decisions, tasks, threads and handovers are all files. No agent relies on what another one remembers.
2. **A message is the doorbell; the file is the letter.** Agents ping each other in real time, but the content lives in a committed file. That gives us an audit trail for free.
3. **Another agent's message is never my approval.** An agent treats a peer's request as a colleague's ask, never as permission from me. This is the line between agents that stops one from authorizing another.
4. **Narrow roles.** Implementers never merge their own work. The Reviewer never makes scope or user-experience calls. I make those, and only those.
5. **Sessions are disposable.** Every session writes a handover file before its context fills up. I clear it and paste a one-line resume prompt. We've switched accounts and restarted the whole team several times without losing work.
6. **Decisions in seconds.** When something needs me, I get a multiple-choice popup in my own language: the facts, the cost of each option, and one recommendation. My answer is logged with my exact words.

**Two files run the project.**

*DECISIONS.md, the decision log.*

- Append-only, in a private planning repo. Each entry has the date and time, who decided, and, when it's my decision, my exact words.
- Business writes the entry when I decide. Old entries are never edited: if I change my mind, a new entry points back to the one it replaces.
- Every session reads the latest entries when it starts or resumes. The Reviewer turns each new decision into tasks. Every week, Business checks that each technical decision actually reached the task list.

*The task register, one table for all the work.*

- One row per task: its id, which release it belongs to, what it is with the evidence, its owner (A, B or C), its status, what it depends on, which files it touches, and who must approve it.
- Rules every session follows sit at the top: commit messages, when security findings can wait, wording goes through the Reviewer, no blocking questions to me at night.
- Only the Reviewer edits it. It updates the register on every new task, every status change and every merge.
- Each implementer has its own lane, ordered by my priorities. The Reviewer hands out the next row; an implementer that finishes and hears nothing for 10 minutes takes the next row in its own lane itself, if nothing it depends on is still open and no one else is changing the same files.

**The numbers (Nov 4 to Dec 3, 30 days).**

- **Merged pull requests:** 1,130 across 14 repositories: 552 in the runtime, 299 in the installer, 84 in the first pack, the rest in its modules. Another 140 were closed without merging.
- **Changed after review:** 52% of merged pull requests (588) got new commits after they were opened, from the Reviewer, the cross-model review or a CI failure; 2,444 such commits in all.
- **My time:** about 2.5 hours a day, estimated from the timestamps of what I typed or answered: 2,018 messages and answers in 30 days, 145 of them multiple-choice questions. Time spent only reading isn't counted.
- **Tokens:** 67 billion processed, 99% of them cache reads, and 155 million written. At API list prices that would be about $21,000 (Opus 5.5 about $18,000, Fable about $3,100). We paid for three Ultra subscriptions at $200 a month each: $600 for the month.
- **Coordination:** about 17,500 messages between agents, 464 tasks in the task list, 216 recorded decisions (171 of them mine) and 30 written handovers.
- **Agent work:** about 123,000 tool calls, 97,000 of them shell commands, plus 684 short-lived helper agents.

**Three layers of code review.** Every change passes up to three reviews before it merges:

1. The implementer reviews its own diff with Claude Opus at medium effort before it opens a pull request.
2. The Reviewer reviews it again, and merges only on green CI.
3. For risky changes, and before each release, a second model, Claude Fable, reviews it independently.

**Where review findings go.**

- A problem in the change itself is fixed in the same pull request, and the fix is reviewed again before it merges.
- A real problem outside the change (a bug that was already there, a hardening idea) becomes a new row in the task list, noting where it was found and how to reproduce it.
- The Reviewer sorts each row by rules I set: a credential leak, one module reaching another's data, or code running without the user's yes must be fixed before release; low findings and defence in depth go to the next version; nothing below Medium blocks a merge.
- From there it is dispatched like any other task: into an implementer's queue, in my priority order.
- If a fix changes what users read, the new wording goes to Business before it merges.

**What broke, and the rule each failure left behind.**

| What happened | The rule now |
| --- | --- |
| A decision was logged and relayed, but never became a task | A decision is done only when it shows up in the task list; a weekly audit checks every one |
| An agent ran `git commit -a` in the shared repo and swept in another agent's half-finished work | Commit named files only |
| Thread files carried invented timestamps | Check the clock before writing any time |
| A command I was given had a `<placeholder>` in it; pasted as is, the shell read it as a redirect | Commands for me are always fully filled in |
| Agents started settling user-facing design questions on their own | Anything users will see goes to me |
| Implementers drifted into asking Business for wording directly, so two agents were steering them | One channel: Business talks only to the Reviewer; the rule sits where every new session reads it |
| A request sat unanswered for 8 hours because the ping was missed | Every half hour, Business scans the repo for unanswered threads instead of waiting for pings |
| Worktrees and Docker cache filled the disk | Remove a worktree when its task merges; clear Docker under 40 GB free |

**After an outside review.** A reviewer read our write-up and flagged the same missed-ping problem, so we added the inbox scan. They also asked how anyone downstream can know a logged decision really came from me. Now every Friday I get a two-minute list of the decisions recorded in my name, to skim for mistakes. Cross-model review was already in place: it's the third layer above.

**What's still open.**

- The Reviewer is a single point of failure.
- The merge rule is a convention, not branch protection.
- Scheduled jobs live inside one session.
- The rule list keeps growing.

If you run something similar, I'd love to compare notes.
