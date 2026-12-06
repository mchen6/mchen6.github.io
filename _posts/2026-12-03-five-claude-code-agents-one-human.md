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

**How it fits together.**

<figure style="margin: 1.5em 0;">
<svg viewBox="0 0 1000 892" role="img" style="max-width: 100%; height: auto; color: inherit;" font-family="-apple-system, 'Segoe UI', Helvetica, Arial, sans-serif" aria-label="How the five Claude Code agents work together. The human talks only to Business, through multiple-choice popups whose answers are logged word for word. Business messages only the Reviewer; the Reviewer dispatches work to Implementers A, B and C, reviews their pull requests and merges on green CI, with Claude Fable as an independent second reviewer. A hook wakes the Reviewer when work is ready or an implementer is idle. Every agent writes to and reads from one private git repo: the decision log, the task register, inbox threads and handovers. Each session's context is disposable: near 300K tokens it writes a handover, is cleared, and resumes from the handover and the latest decisions.">
  <defs>
    <marker id="a" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" fill="currentColor"/></marker>
    <marker id="h" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" fill="#c2410c"/></marker>
  </defs>
  <g fill="none" stroke="currentColor" stroke-width="1.5">
    <!-- human -->
    <rect x="350" y="20" width="300" height="84" rx="10" stroke="#c2410c" stroke-width="2.5"/>
    <!-- agents -->
    <rect x="40" y="170" width="240" height="70" rx="8"/>
    <rect x="370" y="170" width="260" height="70" rx="8"/>
    <rect x="300" y="320" width="120" height="60" rx="8"/>
    <rect x="440" y="320" width="120" height="60" rx="8"/>
    <rect x="580" y="320" width="120" height="60" rx="8"/>
    <!-- code + fable -->
    <rect x="300" y="420" width="400" height="72" rx="8"/>
    <rect x="740" y="420" width="220" height="72" rx="8"/>
    <!-- hooks and jobs -->
    <rect x="680" y="160" width="280" height="90" rx="8" stroke-dasharray="5 3"/>
    <rect x="40" y="270" width="240" height="72" rx="8" stroke-dasharray="2 3"/>
    <rect x="40" y="380" width="240" height="72" rx="8" stroke-dasharray="5 3" opacity="0.6"/>
    <!-- store -->
    <rect x="30" y="540" width="940" height="112" rx="10" stroke-width="2"/>
    <rect x="40" y="575" width="220" height="66" rx="6"/>
    <rect x="270" y="575" width="220" height="66" rx="6"/>
    <rect x="500" y="575" width="220" height="66" rx="6"/>
    <rect x="730" y="575" width="230" height="66" rx="6"/>
    <!-- lifecycle -->
    <rect x="40" y="712" width="160" height="62" rx="8"/>
    <rect x="230" y="712" width="160" height="62" rx="8"/>
    <rect x="420" y="712" width="160" height="62" rx="8"/>
    <rect x="610" y="712" width="160" height="62" rx="8"/>
    <rect x="800" y="712" width="160" height="62" rx="8"/>
    <rect x="40" y="828" width="920" height="52" rx="8" stroke-dasharray="2 3"/>
  </g>
  <!-- human in the loop -->
  <g fill="none" stroke="#c2410c" stroke-width="2">
    <line x1="150" y1="168" x2="346" y2="42" marker-end="url(#h)"/>
    <line x1="350" y1="88" x2="232" y2="166" marker-end="url(#h)"/>
  </g>
  <!-- agent links -->
  <g fill="none" stroke="currentColor" stroke-width="1.5">
    <line x1="282" y1="197" x2="368" y2="197" marker-end="url(#a)"/>
    <line x1="368" y1="215" x2="282" y2="215" marker-end="url(#a)"/>
    <polyline points="500,240 500,280"/>
    <polyline points="360,280 640,280"/>
    <line x1="360" y1="280" x2="360" y2="318" marker-end="url(#a)"/>
    <line x1="500" y1="280" x2="500" y2="318" marker-end="url(#a)"/>
    <line x1="640" y1="280" x2="640" y2="318" marker-end="url(#a)"/>
    <line x1="360" y1="380" x2="360" y2="418" marker-end="url(#a)"/>
    <line x1="500" y1="380" x2="500" y2="418" marker-end="url(#a)"/>
    <line x1="640" y1="380" x2="640" y2="418" marker-end="url(#a)"/>
    <line x1="738" y1="456" x2="703" y2="456" marker-end="url(#a)"/>
    <line x1="678" y1="205" x2="632" y2="205" stroke-dasharray="4 3"/>
    <line x1="160" y1="240" x2="160" y2="270" stroke-dasharray="2 3"/>
    <line x1="282" y1="416" x2="298" y2="440" stroke-dasharray="4 3" opacity="0.6"/>
    <!-- writes / reads the repo -->
    <line x1="40" y1="518" x2="960" y2="518"/>
    <line x1="150" y1="518" x2="150" y2="537" marker-end="url(#a)"/>
    <line x1="380" y1="518" x2="380" y2="537" marker-end="url(#a)"/>
    <line x1="610" y1="518" x2="610" y2="537" marker-end="url(#a)"/>
    <line x1="845" y1="518" x2="845" y2="537" marker-end="url(#a)"/>
    <!-- lifecycle loop -->
    <line x1="200" y1="743" x2="228" y2="743" marker-end="url(#a)"/>
    <line x1="390" y1="743" x2="418" y2="743" marker-end="url(#a)"/>
    <line x1="580" y1="743" x2="608" y2="743" marker-end="url(#a)"/>
    <line x1="770" y1="743" x2="798" y2="743" marker-end="url(#a)"/>
    <path d="M880,774 L880,798 L120,798 L120,777" marker-end="url(#a)"/>
    <!-- handover written and read -->
    <line x1="520" y1="710" x2="770" y2="644" marker-end="url(#a)" stroke-dasharray="4 3"/>
    <line x1="900" y1="643" x2="900" y2="709" marker-end="url(#a)" stroke-dasharray="4 3"/>
  </g>
  <g fill="currentColor" font-size="12.5">
    <!-- human -->
    <text x="500" y="44" text-anchor="middle" font-size="15" font-weight="700" fill="#c2410c">Human (owner)</text>
    <text x="500" y="64" text-anchor="middle">decides scope, UX, outward acts, money,</text>
    <text x="500" y="80" text-anchor="middle">release go; delegates work order, CI, wording</text>
    <text x="500" y="96" text-anchor="middle" opacity="0.75">about 2.5 hours a day</text>
    <!-- popup labels -->
    <text x="218" y="86" text-anchor="end" fill="#c2410c">popup: facts, options,</text>
    <text x="218" y="102" text-anchor="end" fill="#c2410c">one recommendation</text>
    <text x="218" y="118" text-anchor="end" fill="#c2410c" opacity="0.85">(none 22:00–08:00)</text>
    <text x="296" y="140" fill="#c2410c">answer, logged word for word</text>
    <!-- agents -->
    <text x="160" y="198" text-anchor="middle" font-size="14" font-weight="700">Business</text>
    <text x="160" y="217" text-anchor="middle">the human's only contact</text>
    <text x="160" y="233" text-anchor="middle">decision log · user-facing wording</text>
    <text x="500" y="198" text-anchor="middle" font-size="14" font-weight="700">Reviewer</text>
    <text x="500" y="217" text-anchor="middle">tech lead · only editor of the register</text>
    <text x="500" y="233" text-anchor="middle">hands out work · merges on green CI</text>
    <text x="325" y="190" text-anchor="middle" font-size="11">ping</text>
    <text x="325" y="230" text-anchor="middle" font-size="11">reply</text>
    <text x="652" y="275" font-size="12">dispatch rows · review PRs</text>
    <text x="360" y="347" text-anchor="middle" font-weight="700">Implementer A</text>
    <text x="360" y="365" text-anchor="middle" font-size="11.5">own queue</text>
    <text x="500" y="347" text-anchor="middle" font-weight="700">Implementer B</text>
    <text x="500" y="365" text-anchor="middle" font-size="11.5">own queue</text>
    <text x="640" y="347" text-anchor="middle" font-weight="700">Implementer C</text>
    <text x="640" y="365" text-anchor="middle" font-size="11.5">own queue</text>
    <text x="652" y="404" font-size="12">PR, after self-review</text>
    <!-- code + fable -->
    <text x="500" y="442" text-anchor="middle" font-weight="700">Code repos</text>
    <text x="500" y="460" text-anchor="middle">one git worktree per implementer → PR → CI</text>
    <text x="500" y="478" text-anchor="middle"><tspan font-weight="700">HOOK</tspan> (git pre-commit, main repo): lint + API contract check</text>
    <text x="850" y="444" text-anchor="middle" font-weight="700">Claude Fable</text>
    <text x="850" y="462" text-anchor="middle">independent second review</text>
    <text x="850" y="478" text-anchor="middle">risky changes, before release</text>
    <!-- hooks and jobs -->
    <text x="694" y="181" font-weight="700">HOOK (live): dispatch watcher</text>
    <text x="694" y="199">runs on the Reviewer's SessionStart / Stop</text>
    <text x="694" y="216">checks the register every 5 min</text>
    <text x="694" y="233">wakes it: work ready, or idle &gt; 10 min</text>
    <text x="52" y="290" font-weight="700">Scheduled (in-session cron)</text>
    <text x="52" y="308">every 30 min: idle check + inbox scan</text>
    <text x="52" y="325">daily usage report · Friday audit</text>
    <text x="52" y="400" font-weight="700" opacity="0.7">HOOKS (planned)</text>
    <text x="52" y="418" opacity="0.7">refuse git commit -a</text>
    <text x="52" y="435" opacity="0.7">give the current time each turn</text>
    <!-- store -->
    <text x="500" y="512" text-anchor="middle" font-size="12">every agent writes here as files, and reads it at start</text>
    <text x="44" y="563" font-size="14" font-weight="700">Shared memory: one private planning repo (git)</text>
    <text x="150" y="600" text-anchor="middle" font-weight="700">DECISIONS.md</text>
    <text x="150" y="618" text-anchor="middle">append-only, who and when</text>
    <text x="150" y="634" text-anchor="middle">Business writes</text>
    <text x="380" y="600" text-anchor="middle" font-weight="700">Task register</text>
    <text x="380" y="618" text-anchor="middle">one row per task</text>
    <text x="380" y="634" text-anchor="middle">Reviewer edits</text>
    <text x="610" y="600" text-anchor="middle" font-weight="700">Inbox threads</text>
    <text x="610" y="618" text-anchor="middle">the letter behind each ping</text>
    <text x="610" y="634" text-anchor="middle">scanned every 30 min</text>
    <text x="845" y="600" text-anchor="middle" font-weight="700">Handovers</text>
    <text x="845" y="618" text-anchor="middle">the checkpoint a session</text>
    <text x="845" y="634" text-anchor="middle">writes before it is cleared</text>
    <!-- lifecycle -->
    <text x="44" y="700" font-size="14" font-weight="700">Context management: every session is disposable</text>
    <text x="682" y="686" font-size="11.5">writes</text>
    <text x="908" y="680" font-size="11.5">reads</text>
    <text x="120" y="737" text-anchor="middle" font-weight="700">Work</text>
    <text x="120" y="755" text-anchor="middle" font-size="11.5">helper agents read wide,</text>
    <text x="120" y="769" text-anchor="middle" font-size="11.5">return only conclusions</text>
    <text x="310" y="737" text-anchor="middle" font-weight="700">Near 300K tokens</text>
    <text x="310" y="755" text-anchor="middle" font-size="11.5">/autocompact 300k</text>
    <text x="310" y="769" text-anchor="middle" font-size="11.5">is only the backstop</text>
    <text x="500" y="737" text-anchor="middle" font-weight="700">Write handover</text>
    <text x="500" y="755" text-anchor="middle" font-size="11.5">commit + push:</text>
    <text x="500" y="769" text-anchor="middle" font-size="11.5">the checkpoint</text>
    <text x="690" y="737" text-anchor="middle" font-weight="700">/clear</text>
    <text x="690" y="755" text-anchor="middle" font-size="11.5">the human clears it</text>
    <text x="690" y="769" text-anchor="middle" font-size="11.5">at a clean break</text>
    <text x="880" y="737" text-anchor="middle" font-weight="700">Resume prompt</text>
    <text x="880" y="755" text-anchor="middle" font-size="11.5">one line: read the handover</text>
    <text x="880" y="769" text-anchor="middle" font-size="11.5">and the latest decisions</text>
    <text x="500" y="815" text-anchor="middle" font-size="11.5" opacity="0.8">and back to work</text>
    <text x="56" y="850" font-weight="700">Loaded at every start:</text>
    <text x="200" y="850">CLAUDE.md rules + Claude Code auto-memory (standing preferences and lessons;</text>
    <text x="200" y="868">Business has its own, the four tech sessions share one). Nothing else carries over except files.</text>
  </g>
</svg>
<figcaption>How the five agents fit together. The human (orange) talks only to Business, by multiple-choice popups whose answers are logged word for word. Agents ping each other in real time, but what matters lives as files in one private git repo. Each session is cleared before its context fills, and resumes from its handover.</figcaption>
</figure>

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
