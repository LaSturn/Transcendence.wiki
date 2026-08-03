# PM / Scrum Master Role and Boundaries

## 1. Purpose of this document

This document defines the responsibilities and limits of the Project Manager / Scrum Master (Christian) role for our Transcendence project.

The goal is to make the role clear for the whole team, avoid misunderstandings, and agree on how we work together.

This document should be reviewed and validated by the team.

---

## 2. Roles

Current project roles:

| Role | Responsible |
|---|---|
| Product Owner | Dibran |
| Project Manager / Scrum Master | Christian |
| Technical Lead | Philippe |
| Developers | Whole team |


This document only describes the PM responsibility.

---

## 3. PM role summary

The PM  is responsible for making sure that the team works in a clear, organized, and coordinated way.

The PM does not replace the Product Owner, the Technical Lead, or the developers.

The PM helps the team answer these questions:

```txt
Who is doing what?
What is blocked?
What is the next priority?
What decision is missing?
What must be ready for the next milestone?
Is the work visible, documented, and reviewable?
```

The PM is not the boss of the team.

The PM is responsible for the process, visibility, coordination, and follow-up.

---

## 4. What is my responsibility as PM

As PM, Christian is responsible for the following topics.

---

### 4.1 Team coordination

I am responsible for helping the team stay coordinated.

This includes:

- preparing meetings;
- proposing meeting agendas;
- keeping meetings focused;
- making sure decisions are written down;
- making sure action items are clear;
- making sure blockers are visible;
- following up on important open points.


---

### 4.2 GitHub workflow

I am responsible for setting up and maintaining the team workflow on GitHub.

This includes:

- GitHub Issues;
- GitHub Project Board;
- labels;
- milestones;
- branch workflow;
- Pull Request rules;
- issue templates;
- PR template;
- basic GitHub Actions;
- branch protection;
- documentation of the workflow.

The goal is not to create bureaucracy.

The goal is to make work visible and avoid chaos.

---

### 4.3 Project Board hygiene

I am responsible for keeping the GitHub Project Board usable.

This means checking that issues are not vague or abandoned.

I can ask team members to update:

- issue status;
- assignee;
- priority;
- milestone;
- size;
- blockers;
- acceptance criteria.

However, each developer remains responsible for updating their own tasks.

The PM monitors the board, but does not own every issue.

---

### 4.4 Meetings and follow-up

I am responsible for organizing and structuring meetings.

This includes:

- preparing the agenda;
- identifying blocked tasks before the meeting;
- checking decisions needed;
- keeping notes if needed;
- writing or coordinating meeting minutes;
- confirming next actions.

A meeting should normally answer:

```txt
What was done?
What is currently blocked?
What decisions are needed?
What is the next step for each block?
```

---

### 4.5 Risk and blocker tracking

I am responsible for making risks and blockers visible.

This includes:

- tracking blockers in GitHub;
- keeping `docs/RISKS.md` updated;
- asking for help when a blocker is not moving;
- making dependencies between blocks visible;
- warning the team when something threatens the deadline.


The PM does not solve every blocker alone.

The PM makes sure the blocker is visible and assigned to the right people.

---

### 4.6 Documentation coordination

I am responsible for making sure the project documentation exists and stays usable.

This includes:

- GitHub workflow documentation;
- meeting notes;
- project decisions;
- risk register;
- contribution tracking;
- module tracking;
- README coordination.

The PM does not write all technical documentation alone.

Each block owner must document their own work.

The PM makes sure this documentation is not forgotten.

---

### 4.7 Definition of Done

I am responsible for proposing and enforcing a shared Definition of Done.

A task should not be considered done only because it works locally on one machine.

A task is done when:

- the code or documentation is merged;
- the related issue acceptance criteria are completed;
- the Pull Request was reviewed if needed;
- the feature runs locally or in Docker if relevant;
- no new blocking issue is introduced;
- documentation is updated if needed.

For a module, the expected deliverables are:

1. backend / API / logic;
2. frontend / minimal UI;
3. test or demo scenario;
4. short documentation.

---

### 4.8 Evaluation preparation coordination

I am responsible for coordinating the preparation for the project evaluation from a project management point of view.

This means helping the team make sure that the following elements are clear, documented, and easy to explain:

- the project idea;
- the role distribution;
- how the work was organized and divided;
- how the team communicated and coordinated;
- how GitHub Issues, Pull Requests, Project Board, and documentation were used;
- the chosen modules and their implementation status;
- the contribution of each member.

This responsibility comes from the project management expectations of the subject, especially the need to explain team organization, task distribution, communication, coordination, and individual contributions during evaluation.

The PM does not replace each developer during the evaluation.

Each member remains responsible for understanding and explaining:

- their own technical block;
- their own code;
- their own contribution;
- the modules they worked on.

The PM helps structure the preparation, but the evaluation remains a shared team responsibility.
---

## 5. What is not my responsibility as PM

The PM role has limits.

The following points are not my responsibility as PM.

---

### 5.1 I do not own the product backlog alone

The Product Owner is responsible for:

- product vision;
- feature priorities;
- deciding what brings value;
- maintaining the product backlog direction;
- validating product scope.

As PM, I can help structure the backlog and make it visible.

But I do not decide product priorities alone.

---

### 5.2 I do not decide the technical architecture alone

The Technical Lead is responsible for:

- architecture decisions;
- stack decisions;
- technical quality;
- critical code reviews;
- technical consistency.

As PM, I can organize discussions and document decisions.

But I do not make technical architecture decisions alone.

---

### 5.3 I do not write everyone’s code

Each developer is responsible for their assigned block.

The PM does not become the fallback developer for every unfinished task.

If a task is blocked or late, the PM helps make it visible and organize a solution.

But the owner of the task remains responsible for the task.

---

### 5.4 I do not validate technical quality alone

Technical quality is mainly the responsibility of:

- the Technical Lead;
- the developer who wrote the code;
- the reviewers.

As PM, I can check that a PR exists, that it was reviewed, and that CI passes.

But I do not replace technical review.

---

### 5.5 I do not manage personal schedules in detail

Each member is responsible for communicating their availability.

The PM can track team availability and adapt planning.

But each member must communicate early if they are unavailable, blocked, or late.

---

### 5.6 I do not hide problems

If something is blocked, unclear, late, or risky, the PM should make it visible.

The PM role is not to pretend everything is fine.

The PM role is to help the team react early.

---

## 6. Shared responsibilities

Some responsibilities are shared.

| Topic | Main owner | Shared with |
|---|---|---|
| Product priorities | Product Owner | PM, team |
| Technical architecture | Technical Lead | PM, developers |
| GitHub workflow | PM | Whole team |
| Issues | Task owner | PM |
| Pull Requests | Developer | Reviewer, Tech Lead |
| Documentation | Task/block owner | PM |
| Risks | PM | Whole team |
| Final README | PM coordination | Whole team |
| Evaluation readiness | PM coordination | Whole team |

---

## 7. Practical rules

### Rule 1 — Every task should be visible

If someone is working on something important, it should normally exist as a GitHub Issue.

---

### Rule 2 — Every important decision should be written down

Important decisions should go into:

```txt
docs/DECISIONS.md
```

or another relevant documentation file.

---

### Rule 3 — Blockers must be reported early

If a task is blocked, the owner should:

- move it to `Blocked`;
- explain why it is blocked;
- mention who or what is needed to unblock it.

---

### Rule 4 — Pull Requests should be reviewable

A PR should be small enough to be reviewed.

Large PRs should be avoided when possible.

---

### Rule 5 — Documentation is part of the work

A feature is not fully done if nobody can explain how it works.

---

## 8. How the PM will work with the team

The PM can ask questions such as:

```txt
Is this task still in progress?
Is this issue blocked?
Do we need a decision here?
Who owns this task?
Is this documented?
Can this be demonstrated?
Is this ready for review?
```

These questions are not meant to control people.

They are meant to protect the project from last-minute chaos.

---

## 9. Expected behavior from the team

To make the PM role useful, each team member should:

- keep their issues updated;
- communicate blockers early;
- open Pull Requests instead of pushing directly to protected branches;
- review PRs when asked;
- document their own technical work;
- be honest about progress;
- ask for help early when needed.

---

## 10. Boundaries summary

### PM is responsible for

```txt
Coordination
Meetings
GitHub workflow
Task visibility
Blocker tracking
Risk tracking
Documentation follow-up
Project board hygiene
Evaluation preparation
```

### PM is not responsible for

```txt
Deciding product priorities alone
Deciding architecture alone
Writing everyone’s code
Fixing every blocker personally
Replacing technical review
Owning every issue
Guaranteeing modules implemented by others
```

---

## 11. Team validation

This document should be validated by the team.

Validation means that the team agrees on:

- what the PM role covers;
- what the PM role does not cover;
- how GitHub will be used;
- how issues and blockers will be tracked;
- how decisions will be documented.

Once validated, this document becomes the reference for the PM / Scrum Master role during the project.

---

## 12. Short version

The PM does not command the team.

The PM makes sure the team can work clearly, communicate early, track tasks, see blockers, document decisions, and deliver a stable project.

The PM protects the project process.

The Product Owner protects the product direction.

The Technical Lead protects the technical direction.

Each developer owns their assigned work.