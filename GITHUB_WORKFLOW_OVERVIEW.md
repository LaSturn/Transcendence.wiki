# GitHub Workflow Overview

## 1. Purpose of this document

This document explains how our GitHub repository is organized for the Transcendence project.

The goal is to keep the project clean, understandable, and easy to coordinate as a team of 5 developers.

This setup is used to:

- track tasks clearly;
- avoid broken code on stable branches;
- organize Pull Requests and reviews;
- document decisions;
- prepare the final evaluation;
- show a clean project management process.

The official Transcendence subject expects the team to explain how the work was organized, how tasks were divided, how communication was handled, and how each member contributed.

---

## 2. Repository structure

The repository is organized with the following base structure:

```txt
Transcendence/
├── frontend/
├── backend/
├── blockchain/
├── infra/
├── docs/
├── .github/
├── .env.example
├── .gitignore
└── README.md
```

### Folder roles

| Folder | Purpose |
|---|---|
| `frontend/` | Frontend application |
| `backend/` | Backend API and server logic |
| `blockchain/` | Smart contracts and blockchain-related code |
| `infra/` | Docker, NGINX, HTTPS, deployment files |
| `docs/` | Project documentation |
| `.github/` | GitHub templates and GitHub Actions workflows |

---

## 3. Branch workflow

We use the following branches:

```txt
main
develop
feature/*
fix/*
docs/*
```

### Branch roles

| Branch | Role |
|---|---|
| `main` | Stable and demonstrable version |
| `develop` | Integration branch for validated work |
| `feature/*` | New features |
| `fix/*` | Bug fixes |
| `docs/*` | Documentation changes |

### Main rule

Nobody works directly on `main`.

Normal workflow:

```txt
feature/* or docs/*
        ↓ Pull Request
develop
        ↓ when stable
main
```

Example:

```txt
docs/github-workflow-overview
        ↓ Pull Request
develop
```

---

## 4. GitHub Project Board

We use one central GitHub Project:

```txt
Transcendence – Project Board
```

This board is used to track the whole project.

It contains issues and Pull Requests from all blocks:

- Infra / Docker / Blockchain
- Pong + AI
- Realtime + Tournament
- Auth / User Management
- Frontend + Chat
- Documentation
- Project Management

---

## 5. Project statuses

The board uses the following statuses:

| Status | Description |
|---|---|
| `Backlog` | Task identified but not yet planned. |
| `Ready` | Ready to be started. |
| `In Progress` | Currently being worked on. |
| `In Review` | Waiting for review or validation. |
| `Blocked` | Cannot continue due to an issue or dependency. |
| `Done` | Completed and validated. |

### Usage

A task normally moves like this:

```txt
Backlog → Ready → In Progress → In Review → Done
```

If there is a problem:

```txt
In Progress → Blocked
```

---

## 6. Project views

The GitHub Project contains several views.

### Board

Main PM view.

Used to see the current status of all tasks.

### Table

Detailed project view.

Used to see all fields clearly:

- Status
- Priority
- Area
- Module
- Size
- Milestone
- Owner
- Assignee
- Linked Pull Request

### By Person

Grouped by `Owner`.

Used to see who is responsible for what.

### By Module

Grouped by Transcendence module.

Used to check progress on each module.

### Blocked / Decisions

Used during meetings to identify blockers and decisions that must be resolved.

---

## 7. Issues

Issues are used to track work.

An issue represents one clear task, problem, question, blocker, or decision that must be visible to the team.

Examples:

```txt
[Frontend/Chat] Create basic chat UI prototype
[Auth] Fix login error with valid credentials
[Infra] Create initial Docker Compose prototype
[Pong] Create local Pong canvas prototype
```

Each issue should contain:

- a clear title;
- a goal;
- context;
- acceptance criteria;
- assignee;
- labels;
- milestone;
- project fields.

---

### 7.1 Types of issues

Different types of issues can be created depending on the situation.

| Issue type | Description |
|---|---|
| **Feature** | Something new that must be implemented. |
| **Bug** | Something that does not work as expected and must be fixed. |
| **Documentation** | Documentation that must be written, updated, or improved. |
| **Chore** | Setup, maintenance, configuration, or technical cleanup. |
| **Research** | Technical investigation before making a decision or implementation. |
| **Decision** | A topic that requires a team decision. |
| **Blocker** | A problem that prevents someone from continuing their work. |
| **Question** | A clarification needed from another team member or technical block. |
| **Refactor** | Code improvement without changing the visible behavior. |
| **Test** | Test, validation task, or demo scenario. |
| **PM / Organization** | Project management, workflow, planning, meetings, or coordination task. |

---

### 7.2 Examples by issue type

| Issue type | Example |
|---|---|
| **Feature** | `[Frontend/Chat] Create basic chat UI prototype` |
| **Bug** | `[Auth] Fix login error with valid credentials` |
| **Documentation** | `[Docs] Document GitHub workflow` |
| **Chore** | `[Setup] Add Pull Request template` |
| **Research** | `[Blockchain] Research Avalanche score storage` |
| **Decision** | `[Decision] Choose JWT or session cookies for authentication` |
| **Blocker** | `[Frontend/Chat] Blocked by missing Socket.IO auth contract` |
| **Question** | `[Auth] Clarify User response format for frontend` |
| **Refactor** | `[Frontend] Refactor layout components` |
| **Test** | `[Test] Validate full login and chat flow` |
| **PM / Organization** | `[PM] Validate GitHub workflow with the team` |

---

### 7.3 Acceptance criteria

Each issue should define when the task is considered done.

Acceptance criteria must be clear, concrete, and verifiable.

Example:

```md
## Acceptance criteria

- [ ] Chat page or component exists
- [ ] Message list area exists
- [ ] Message input field exists
- [ ] Send button exists
- [ ] Basic responsive layout
- [ ] No browser console error
```

---

### 7.4 Rule

If something must be done, fixed, decided, clarified, or tracked, it should usually be visible as an issue.

The goal is not to create bureaucracy.

The goal is to make work visible, understandable, and easy to follow.

---

## 8. Labels

Labels classify issues and Pull Requests.

We use several label categories.

### Type labels

Used to describe the kind of work.


| Label | Meaning |
|---|---|
| `type:feature` | New feature |
| `type:bug` | Bug fix |
| `type:docs` | Documentation |
| `type:chore` | Project or technical maintenance |
| `type:refactor` | Internal code improvement without behavior change |
| `type:test` | Tests |

---

### Area labels

Used to describe which part of the project is affected.

| Label | Meaning |
|---|---|
| `area:frontend` | Frontend application |
| `area:backend` | Backend application |
| `area:pong` | Pong game logic |
| `area:realtime` | WebSockets / realtime communication |
| `area:tournament` | Tournament system |
| `area:auth` | Authentication / login / register |
| `area:chat` | Chat system |
| `area:infra` | Docker, NGINX, HTTPS, deployment |
| `area:blockchain` | Avalanche / smart contracts |
| `area:database` | Database schema, ORM, migrations |
| `area:docs` | Documentation |
| `area:project-management` | Project organization, meetings, workflow |

---

### Priority labels

Used to indicate importance.

| Priority | Meaning |
|---|---|
| `P0-critical` | Blocks the project or evaluation |
| `P1-high` | Important for core features/modules |
| `P2-medium` | Useful but not urgent |
| `P3-low` | Nice-to-have or bonus |

---

### Status labels

Used only for special situations.


| Label | Meaning |
|---|---|
| `status:blocked` | The task cannot continue |
| `status:needs-decision` | The team must make a decision |

Normal task progress is tracked with the GitHub Project `Status` field, not mainly with labels.

---

### Module labels

Used to link tasks to official Transcendence modules.

| Label | Module |
|---|---|
| `module:web-frameworks` | Frontend + backend framework |
| `module:web-based-game` | Complete Pong web game |
| `module:remote-players` | Remote players |
| `module:user-management` | User management / profiles / authentication |
| `module:user-interaction` | Chat, profiles, friends |
| `module:blockchain` | Tournament scores on blockchain |
| `module:ai-opponent` | AI opponent |
| `module:tournament` | Tournament system |
| `module:orm` | ORM for database access |

---

## 9. Project fields

In addition to labels, the GitHub Project uses custom fields.

| Field | Purpose |
|---|---|
| `Status` | Current task state |
| `Owner` | Functional owner of the task |
| `Priority` | Importance of the task |
| `Area` | Technical area |
| `Module` | Related Transcendence module |
| `Size` | Estimated task size |
| `Target date` | Expected target date |

### Owner vs Assignee

`Owner` is used for the Project Board view.

`Assignee` is the GitHub user assigned to the issue.

In most cases, both should refer to the same person.

Example:

```txt
Owner: Christian
Assignee: @LaSturn
```

---

### Size values

| Size | Meaning |
|---|---|
| `S` | Small task |
| `M` | Normal task |
| `L` | Large task |
| `XL` | Too large, must be split |

Rule:

If an issue is `XL`, it should be split into smaller issues.

---

## 10. Milestones

Milestones group issues by project phase.

Current milestones:

| Milestone | Goal |
|---|---|
| `M0 – Project setup` | GitHub setup, documentation, workflow |
| `M1 – Local playable Pong` | First local Pong prototype |
| `M2 – Auth + user profiles` | Authentication and profiles |
| `M3 – Remote play + WebSockets` | Remote 1v1 gameplay |
| `M4 – Tournament + chat` | Tournament and chat |
| `M5 – AI + blockchain` | AI opponent and blockchain integration |
| `M6 – Final polish / Evaluation` | Stabilization and final delivery |

---

## 11. Pull Requests

Every meaningful change should go through a Pull Request.

A Pull Request is used to:

- explain what changed;
- link the issue;
- request review;
- run GitHub Actions checks;
- validate the change before merging.

Normal PR target:

```txt
feature/* → develop
docs/* → develop
fix/* → develop
```

Stable release PR:

```txt
develop → main
```

### Pull Request template

The repository contains:

```txt
.github/pull_request_template.md
```

This template asks for:

- linked issue;
- what changed;
- why the change is needed;
- how to test;
- checklist;
- impacted areas.

---

## 12. Issue templates

The repository contains issue templates:

```txt
.github/ISSUE_TEMPLATE/feature.md
.github/ISSUE_TEMPLATE/bug.md
.github/ISSUE_TEMPLATE/documentation.md
```

They are used to keep issues consistent and avoid vague tasks.

---

## 13. Branch protection

Protected branches are used to prevent accidental changes to important branches.

### `main`

`main` is the stable branch.

Rules:

- Pull Request required.
- At least 1 approving review required.
- Conversations must be resolved before merge.
- Direct push should not be used.
- CI checks can be required once stable.

### `develop`

`develop` is the integration branch.

Rules:

- Pull Request required.
- At least 1 approving review required.
- Conversations must be resolved before merge.

### Feature branches

No protection is needed for:

```txt
feature/*
fix/*
docs/*
```

These branches are working branches.

---

## 14. GitHub Actions

The repository contains a basic GitHub Actions workflow:

```txt
.github/workflows/ci.yml
```

This workflow runs automatically on:

- Pull Requests to `develop`;
- Pull Requests to `main`;
- pushes to `develop`;
- pushes to `main`;
- manual trigger with `workflow_dispatch`.

The current basic CI checks: this is provisory to improve if needed !!!

- `README.md` exists;
- `.gitignore` exists;
- `.env.example` exists;
- `docs/` exists;
- `.github/` exists;
- `.env` is not committed;
- `docker-compose.yml` is valid if present.

This CI is intentionally simple at the beginning.

Later, it should be extended with:

- frontend build;
- backend build;
- tests;
- linting;
- Docker build.

---

## 15. Documentation

Documentation is stored in:

```txt
docs/
```

Current documentation files:

```txt
docs/DECISIONS.md
docs/GIT_WORKFLOW.md
docs/PROJECT_MANAGEMENT.md
docs/RISKS.md
docs/ARCHITECTURE.md
docs/MODULES.md
docs/CONTRIBUTIONS.md
docs/GITHUB_WORKFLOW_OVERVIEW.md
```

Documentation rules:

- meeting notes go into `docs/meetings/`;
- important decisions go into `docs/DECISIONS.md`;
- risks go into `docs/RISKS.md`;
- GitHub workflow is explained in `docs/GIT_WORKFLOW.md` and this document;
- contributions are tracked progressively in `docs/CONTRIBUTIONS.md`.

---

## 16. Definition of Done

A task is considered done only if:

- the related code or documentation is merged;
- the task was reviewed if needed;
- the feature runs locally if it is code;
- no new browser console error is introduced;
- no secret or `.env` file is committed;
- documentation is updated if needed;
- the issue acceptance criteria are completed.

For modules, a feature should ideally include:

1. backend / API / logic;
2. frontend / minimal UI;
3. test or demo scenario;
4. short documentation.

---

## 17. Team responsibilities

### Product Owner

Responsible for:

- product vision;
- product priorities;
- backlog direction;
- validating what brings value to the project.

### Project Manager / Scrum Master

Responsible for:

- coordination;
- meetings;
- GitHub workflow;
- task visibility;
- blockers;
- documentation tracking;
- project board hygiene.

### Technical Lead

Responsible for:

- architecture decisions;
- technical quality;
- critical code reviews;
- technical consistency.

### Developers

Responsible for:

- implementing assigned features;
- creating branches;
- opening Pull Requests;
- reviewing code;
- documenting their work.

---

## 18. Standard workflow for a developer

1. Pick an issue from the Project Board.
2. Move it to `In Progress`.
3. Create a branch from `develop`.

```bash
git switch develop
git pull origin develop
git switch -c feature/my-feature
```

4. Work and commit.

```bash
git add .
git commit -m "Add my feature"
```

5. Push the branch.

```bash
git push -u origin feature/my-feature
```

6. Open a Pull Request to `develop`.
7. Wait for CI and review.
8. Fix requested changes if needed.
9. Merge after approval.
10. Move issue to `Done`.

---

## 19. Meeting usage

During meetings, we use the GitHub Project Board to review:

1. blocked tasks;
2. tasks in progress;
3. tasks waiting for review;
4. tasks ready to start;
5. decisions needed;
6. next priorities.

The main meeting view is:

```txt
Board
```

The most important column is:

```txt
Blocked
```

Blocked tasks must be discussed early.

---


## 20. Summary

The GitHub setup is based on:

- one repository;
- one central Project Board;
- clear branches;
- issues for task tracking;
- labels for classification;
- milestones for project phases;
- Pull Requests for validation;
- branch protection for `main` and `develop`;
- GitHub Actions for automatic checks;
- documentation in `docs/`.

The goal is not to create bureaucracy.

The goal is to keep the project visible, stable, coordinated, and demonstrable.