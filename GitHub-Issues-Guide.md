# GitHub Issues – How to create an issue correctly

## TL;DR

Use GitHub issues to make work visible and easy to track.

A good issue should always answer:

```txt
What must be done?
Why is it needed?
Who is responsible?
When is it done?
Which part of the project is affected?
```

Minimum checklist before creating an issue:

```txt
[ ] Clear title: [Area] Clear action
[ ] Goal section
[ ] Context section
[ ] Acceptance criteria with checkboxes
[ ] Assignee selected
[ ] Type label selected
[ ] Area label selected
[ ] Milestone selected
[ ] Added to Transcendence – Project Board
[ ] Project fields filled when possible
```

Basic rule:

```txt
No issue = hard to track.
No acceptance criteria = unclear task.
No assignee = no owner.
No milestone = no planning.
```

---

## 1. Purpose

This document explains how to create a GitHub issue correctly for the Transcendence project.

Issues are used to make work visible, clear and trackable.

An issue can represent:

- a feature to implement;
- a bug to fix;
- documentation work;
- technical research;
- a decision to make;
- a blocker;
- a question for another project block;
- a project management task.

The goal is not to create bureaucracy.

The goal is to know clearly:

```txt
What must be done?
Why?
Who is responsible?
When is it done?
Which part of the project is affected?
```

---

## 2. Basic rule

An issue should represent **one clear task**.

Good issue:

```txt
[Frontend] Create login page skeleton
```

Bad issue:

```txt
Do frontend
```

Good issue:

```txt
[Auth] Define User and Friend database schema
```

Bad issue:

```txt
Auth stuff
```

---

## 3. Before creating an issue

Before creating an issue, ask yourself:

```txt
Is this a real task?
Is it clear enough?
Can another team member understand what must be done?
Can we verify when it is finished?
```

If yes, create the issue.

If the topic is not clear yet, create a **question** or **decision** issue instead.

Example:

```txt
[Decision] Choose JWT or session cookies for authentication
```

---

## 4. Where to create an issue

Go to the GitHub repository:

```txt
Transcendence
```

Then:

```txt
Issues → New issue
```

If templates are available, choose the right template:

| Template | When to use it |
|---|---|
| Feature | New feature or implementation task |
| Bug | Something does not work |
| Documentation | Documentation to create or update |
| Blank issue | Question, decision, blocker, research, PM task |

---

## 5. Title format

Use this format:

```txt
[Area] Clear action
```

Examples:

```txt
[Frontend] Create login page skeleton
[Chat] Define Message JSON format
[Auth] Define User and Friend schema
[Infra] Create Docker Compose skeleton
[Pong] Create Phaser Pong prototype
[Realtime] Research Go and Redis communication
[PM] Validate GitHub workflow with the team
[Docs] Add issue creation guide
```

The title should be short but precise.

Avoid:

```txt
Frontend
Bug
Need help
Research
Improve stuff
```

---

## 6. Description structure

Each issue should contain at least:

```md
## Goal

Explain what must be done.

## Context

Explain why this issue exists.

## Acceptance criteria

- [ ] Clear condition 1
- [ ] Clear condition 2
- [ ] Clear condition 3
```

Optional sections:

```md
## Notes

Extra information, links, questions or technical details.

## Dependencies

Mention if this task depends on another person, issue or decision.
```

---

## 7. Example of a good issue

```md
# [Frontend] Create login page skeleton

## Goal

Create the first skeleton of the login page.

## Context

The frontend needs a login page before the auth API is ready.  
For now, the page can use fake submit behavior.

## Acceptance criteria

- [ ] `/login` route exists
- [ ] Login page displays an email field
- [ ] Login page displays a password field
- [ ] Submit button exists
- [ ] Empty fields show a simple validation error
- [ ] Page is accessible from the navbar or home page
- [ ] No browser console error

## Notes

No real backend connection is required yet.
```

---

## 8. Acceptance criteria

Acceptance criteria define when the issue is finished.

They must be concrete and verifiable.

Bad example:

```txt
Login works.
```

Better example:

```md
- [ ] `/login` route exists
- [ ] Email input exists
- [ ] Password input exists
- [ ] Submit button exists
- [ ] Basic validation exists
- [ ] No browser console error
```

Bad example:

```txt
Research Redis.
```

Better example:

```md
- [ ] Redis use case is explained
- [ ] Pros and cons are listed
- [ ] Impact on Go/NestJS communication is described
- [ ] Recommendation is written
- [ ] Open questions are listed
```

---

## 9. Assignee

The assignee is the person responsible for the issue.

In the right sidebar:

```txt
Assignees → choose the responsible person
```

Examples:

| Task | Assignee |
|---|---|
| Frontend issue | Christian |
| Pong issue | Philippe |
| Infra issue | Dibran |
| Auth issue | Leotrim |
| Realtime issue | Jimmy |

If two people work together, assign the main responsible person and mention the other person in the description.

Example:

```md
## Dependencies

This issue must be discussed with Jimmy because it depends on Socket.IO authentication.
```

---

## 10. Labels

Labels classify the issue.

Each issue should normally have:

```txt
1 type label
1 or 2 area labels
optionally 1 module label
optionally 1 priority label
optionally 1 status label if blocked or if a decision is needed
```

---

## 11. Type labels

Choose **one** main type.

| Label | When to use it |
|---|---|
| `type:feature` | New feature or implementation |
| `type:bug` | Something is broken |
| `type:docs` | Documentation |
| `type:chore` | Setup, configuration, maintenance |
| `type:refactor` | Code cleanup without behavior change |
| `type:test` | Test, validation, demo scenario |

Examples:

```txt
type:feature
type:docs
type:chore
```

---

## 12. Area labels

Choose the project area affected by the issue.

Available labels:

```txt
area:frontend
area:backend
area:pong
area:realtime
area:tournament
area:auth
area:chat
area:infra
area:blockchain
area:database
area:docs
area:project-management
```

Examples:

| Issue | Area labels |
|---|---|
| Create login page | `area:frontend`, `area:auth` |
| Define Message format | `area:chat`, `area:backend` |
| Create Docker Compose skeleton | `area:infra` |
| Research Go communication | `area:realtime`, `area:backend` |
| Write meeting minutes | `area:docs`, `area:project-management` |

---

## 13. Priority labels

Priority is mainly tracked in the GitHub Project, but a label can also help.

Available labels:

```txt
priority:P0-critical
priority:P1-high
priority:P2-medium
priority:P3-low
```

| Priority | Meaning |
|---|---|
| `P0-critical` | Blocks the project or evaluation |
| `P1-high` | Important for the MVP or current milestone |
| `P2-medium` | Useful but not urgent |
| `P3-low` | Nice-to-have or bonus |

Example:

```txt
priority:P1-high
```

Do not mark everything as critical.

---

## 14. Status labels

Status labels should only be used in special cases.

Available labels:

```txt
status:blocked
status:needs-decision
```

Use `status:blocked` when the responsible person cannot continue.

Example:

```txt
[Frontend/Chat] Blocked by missing Message format
```

Use `status:needs-decision` when the team must make a decision.

Example:

```txt
[Decision] Choose JWT or session cookies
```

Do not use labels for normal progress such as `Ready`, `In Progress` or `Done`.

Normal progress is handled by the `Status` field in the GitHub Project.

---

## 15. Module labels

Use a module label when the issue is related to an official Transcendence module.

Available labels:

```txt
module:web-frameworks
module:web-based-game
module:remote-players
module:user-management
module:user-interaction
module:blockchain
module:ai-opponent
module:tournament
module:orm
```

Examples:

| Issue | Module label |
|---|---|
| Create React frontend skeleton | `module:web-frameworks` |
| Create Pong prototype | `module:web-based-game` |
| Define remote game events | `module:remote-players` |
| Define User schema | `module:user-management` |
| Define chat MVP | `module:user-interaction` |
| Store tournament score on Avalanche | `module:blockchain` |
| Create AI opponent prototype | `module:ai-opponent` |
| Define tournament bracket | `module:tournament` |
| Configure Prisma models | `module:orm` |

---

## 16. Milestone

Each issue must be linked to the correct milestone.

Current milestones:

```txt
M0 – Project setup
M1 – Local playable Pong
M2 – Auth + user profiles
M3 – Remote play + WebSockets
M4 – Tournament + chat
M5 – AI + blockchain
M6 – Final polish / Evaluation
```

Example:

```txt
Milestone: M0 – Project setup
```

---

## 17. Project

Each issue must be added to the project:

```txt
Transcendence – Project Board
```

After adding the issue to the project, fill in the fields:

| Field | Value to choose |
|---|---|
| Status | `Backlog` by default |
| Owner | responsible person |
| Priority | P0 / P1 / P2 / P3 |
| Area | main area |
| Module | related module if relevant |
| Size | S / M / L / XL |
| Target date | if known |

Default rule:

```txt
New issue → Backlog
```

An issue only moves to `Ready` when it is clear and can really be started.

---

## 18. Size

Fill in the `Size` field.

| Size | Meaning |
|---|---|
| `S` | Small task |
| `M` | Normal task |
| `L` | Large task |
| `XL` | Too large, must be split |

Rule:

```txt
If an issue is XL, it must be split into smaller issues.
```

---

## 19. Create your first issue step by step

### Step 1 — Open the repository

Go to:

```txt
GitHub → Transcendence repository
```

### Step 2 — Open Issues

Click:

```txt
Issues
```

Then:

```txt
New issue
```

### Step 3 — Choose a template

Choose the right template:

```txt
Feature
Bug
Documentation
```

If none fits:

```txt
Blank issue
```

### Step 4 — Write the title

Use:

```txt
[Area] Clear action
```

Example:

```txt
[Frontend] Create login page skeleton
```

### Step 5 — Write the description

Use this structure:

```md
## Goal

## Context

## Acceptance criteria

- [ ] 
- [ ] 
- [ ] 
```

### Step 6 — Add the assignee

In the right sidebar:

```txt
Assignees → choose yourself or the responsible teammate
```

### Step 7 — Add labels

Add at least:

```txt
1 type label
1 area label
```

Example:

```txt
type:feature
area:frontend
priority:P1-high
module:web-frameworks
```

### Step 8 — Add the milestone

Choose the correct milestone.

Example:

```txt
M0 – Project setup
```

### Step 9 — Add to the project

Add the issue to:

```txt
Transcendence – Project Board
```

Then fill in:

```txt
Status: Backlog
Owner: your name
Priority: P1 / P2 / etc.
Area: correct area
Module: correct module if relevant
Size: S / M / L
```

### Step 10 — Create the issue

Click:

```txt
Create issue
```

---

## 20. Example issue for each member

### Christian

```txt
[Frontend] Create frontend navigation flow
```

Labels:

```txt
type:docs
area:frontend
area:docs
priority:P1-high
module:web-frameworks
```

Milestone:

```txt
M0 – Project setup
```

---

### Philippe

```txt
[Pong] Create basic Phaser Pong prototype
```

Labels:

```txt
type:feature
area:pong
priority:P1-high
module:web-based-game
```

Milestone:

```txt
M1 – Local playable Pong
```

---

### Dibran

```txt
[Infra] Create Docker Compose skeleton
```

Labels:

```txt
type:chore
area:infra
priority:P1-high
```

Milestone:

```txt
M0 – Project setup
```

---

### Leotrim

```txt
[Auth] Define User and Friends schema
```

Labels:

```txt
type:docs
area:auth
area:database
priority:P1-high
module:user-management
```

Milestone:

```txt
M0 – Project setup
```

---

### Jimmy

```txt
[Realtime] Research Go and Redis communication
```

Labels:

```txt
type:chore
area:realtime
area:backend
priority:P1-high
status:needs-decision
```

Milestone:

```txt
M0 – Project setup
```

---

## 21. Checklist before creating an issue

Before clicking `Create issue`, check:

```txt
[ ] The title is clear
[ ] The issue has a Goal section
[ ] The issue has a Context section
[ ] The issue has Acceptance criteria
[ ] An Assignee is selected
[ ] At least one type label is selected
[ ] At least one area label is selected
[ ] A Milestone is selected
[ ] The issue is added to the Project Board
[ ] Project fields are filled when possible
```

---

## 22. When to move an issue to Ready

An issue can move from `Backlog` to `Ready` only if:

```txt
The task is clear.
The acceptance criteria are defined.
The dependencies are known.
The priority is understood.
Someone can start working on it.
```

If one of these points is missing, keep the issue in `Backlog`.

---

## 23. When an issue is Done

An issue is done only if:

```txt
The acceptance criteria are completed.
The code or documentation is merged if needed.
The PR is reviewed if needed.
CI passes if applicable.
No new blocker is introduced.
Documentation is updated if needed.
```

Do not move an issue to `Done` simply because work has started.

---

## 24. Simple rule for the team

Use issues to make work visible.

```txt
No issue = hard to track.
No acceptance criteria = unclear task.
No label = hard to filter.
No assignee = no owner.
No milestone = no planning.
```