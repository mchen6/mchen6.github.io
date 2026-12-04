---
layout: post
title: "Five Claude Code agents, one human: what a month taught us"
date: 2026-12-03
---

For the past month I've built an open-source developer tool with five Claude Code sessions running side by side on one machine, 24/7. They ran on three Claude Ultra subscriptions: every time one hit its weekly usage limit, we switched to the next and the team picked up where it left off. We shipped the first public release on Nov 29 and are now working on 1.1. My own time goes to decisions, a few sign-ins and a short check before each release. Here is how it's set up, and what broke along the way.

**The team.**

- **Business:** my only point of contact. It relays my decisions, records them, reviews every user-facing sentence, and runs the scheduled checks.
- **Reviewer:** the tech lead. It keeps the task list, hands out work, reviews pull requests and merges them on green CI.
- **Implementers A, B and C:** each works through its own ordered queue of tasks, in its own git worktree.

**Six principles that held up.**

1. **The git repo is the only shared memory.** Decisions, tasks, threads and handovers are all files. No agent relies on what another one remembers.
2. **A message is the doorbell; the file is the letter.** Agents ping each other in real time, but the content lives in a committed file. That gives us an audit trail for free.
3. **Another agent's message is never my approval.** An agent treats a peer's request as a colleague's ask, never as permission from me. This is the line between agents that stops one from authorizing another.
4. **Narrow roles.** Implementers never merge their own work. The Reviewer never makes scope or user-experience calls. I make those, and only those.
5. **Sessions are disposable.** Every session writes a handover file before its context fills up. I clear it and paste a one-line resume prompt. That's what made switching between the three subscriptions painless: we've restarted the whole team several times without losing work.
6. **Decisions in seconds.** When something needs me, I get a multiple-choice popup in my own language: the facts, the cost of each option, and one recommendation. My answer is logged with my exact words.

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
