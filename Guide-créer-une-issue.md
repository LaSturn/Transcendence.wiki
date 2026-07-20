# GitHub Issues – Comment créer une première issue correctement

## 1. Objectif

Ce document explique comment créer correctement une issue GitHub pour le projet Transcendence.

Les issues servent à rendre le travail visible, clair et suivi.

Une issue peut représenter :

- une fonctionnalité à implémenter ;
- un bug à corriger ;
- une tâche de documentation ;
- une recherche technique ;
- une décision à prendre ;
- un blocage ;
- une question pour un autre bloc ;
- une tâche de project management.

Le but n’est pas de créer de la bureaucratie.

Le but est de savoir clairement :

```txt
Qu’est-ce qui doit être fait ?
Pourquoi ?
Qui en est responsable ?
Quand est-ce terminé ?
Quelle partie du projet est concernée ?
```

---

## 2. Règle de base

Une issue doit représenter **une tâche claire**.

Bonne issue :

```txt
[Frontend] Create login page skeleton
```

Mauvaise issue :

```txt
Do frontend
```

Bonne issue :

```txt
[Auth] Define User and Friend database schema
```

Mauvaise issue :

```txt
Auth stuff
```

---

## 3. Avant de créer une issue

Avant de créer une issue, pose-toi ces questions :

```txt
Est-ce une vraie tâche ?
Est-ce assez clair ?
Est-ce qu’un autre membre peut comprendre ce qu’il faut faire ?
Est-ce qu’on peut vérifier quand c’est terminé ?
```

Si oui, crée l’issue.

Si ce n’est pas encore clair, crée plutôt une issue de type **question** ou **decision**.

Exemple :

```txt
[Decision] Choose JWT or session cookies for authentication
```

---

## 4. Où créer une issue

Aller dans le repository GitHub :

```txt
Transcendence
```

Puis :

```txt
Issues → New issue
```

Si des templates sont disponibles, choisir le bon template :

| Template | Quand l’utiliser |
|---|---|
| Feature | Nouvelle fonctionnalité ou tâche d’implémentation |
| Bug | Quelque chose ne fonctionne pas |
| Documentation | Documentation à créer ou mettre à jour |
| Blank issue | Question, décision, blocage, recherche, tâche PM |

---

## 5. Format du titre

Utiliser ce format :

```txt
[Area] Clear action
```

Exemples :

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

Le titre doit être court, mais précis.

À éviter :

```txt
Frontend
Bug
Need help
Research
Improve stuff
```

---

## 6. Structure de la description

Chaque issue devrait contenir au minimum :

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

Sections optionnelles :

```md
## Notes

Extra information, links, questions or technical details.

## Dependencies

Mention if this task depends on another person, issue or decision.
```

---

## 7. Exemple d’une bonne issue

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

Les acceptance criteria définissent quand l’issue est terminée.

Elles doivent être concrètes et vérifiables.

Mauvais exemple :

```txt
Login works.
```

Meilleur exemple :

```md
- [ ] `/login` route exists
- [ ] Email input exists
- [ ] Password input exists
- [ ] Submit button exists
- [ ] Basic validation exists
- [ ] No browser console error
```

Mauvais exemple :

```txt
Research Redis.
```

Meilleur exemple :

```md
- [ ] Redis use case is explained
- [ ] Pros and cons are listed
- [ ] Impact on Go/NestJS communication is described
- [ ] Recommendation is written
- [ ] Open questions are listed
```

---

## 9. Assignee

L’assignee est la personne responsable de l’issue.

Dans la sidebar de droite :

```txt
Assignees → choisir la personne responsable
```

Exemples :

| Tâche | Assignee |
|---|---|
| Frontend issue | Christian |
| Pong issue | Philippe |
| Infra issue | Dibran |
| Auth issue | Leotrim |
| Realtime issue | Jimmy |

Si deux personnes travaillent ensemble, assigner la personne principale et mentionner l’autre dans la description.

Exemple :

```md
## Dependencies

This issue must be discussed with Jimmy because it depends on Socket.IO authentication.
```

---

## 10. Labels

Les labels servent à classer l’issue.

Chaque issue devrait normalement avoir :

```txt
1 type label
1 ou 2 area labels
éventuellement 1 module label
éventuellement 1 priority label
éventuellement 1 status label si bloqué ou décision nécessaire
```

---

## 11. Type labels

Choisir **un seul** type principal.

| Label | Quand l’utiliser |
|---|---|
| `type:feature` | Nouvelle fonctionnalité ou implémentation |
| `type:bug` | Quelque chose est cassé |
| `type:docs` | Documentation |
| `type:chore` | Setup, configuration, maintenance |
| `type:refactor` | Nettoyage de code sans changement de comportement |
| `type:test` | Test, validation, scénario de démo |

Exemples :

```txt
type:feature
type:docs
type:chore
```

---

## 12. Area labels

Choisir la ou les zones concernées par l’issue.

Labels possibles :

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

Exemples :

| Issue | Area labels |
|---|---|
| Create login page | `area:frontend`, `area:auth` |
| Define Message format | `area:chat`, `area:backend` |
| Create Docker Compose skeleton | `area:infra` |
| Research Go communication | `area:realtime`, `area:backend` |
| Write meeting PV | `area:docs`, `area:project-management` |

---

## 13. Priority labels

La priorité est surtout suivie dans le GitHub Project, mais un label peut aussi aider.

Labels possibles :

```txt
priority:P0-critical
priority:P1-high
priority:P2-medium
priority:P3-low
```

| Priorité | Signification |
|---|---|
| `P0-critical` | Bloque le projet ou l’évaluation |
| `P1-high` | Important pour le MVP ou le milestone courant |
| `P2-medium` | Utile, mais pas urgent |
| `P3-low` | Nice-to-have ou bonus |

Exemple :

```txt
priority:P1-high
```

Ne pas mettre tout en critique.

---

## 14. Status labels

Les labels de statut sont à utiliser seulement dans des cas spéciaux.

Labels possibles :

```txt
status:blocked
status:needs-decision
```

Utiliser `status:blocked` quand la personne ne peut plus avancer.

Exemple :

```txt
[Frontend/Chat] Blocked by missing Message format
```

Utiliser `status:needs-decision` quand l’équipe doit prendre une décision.

Exemple :

```txt
[Decision] Choose JWT or session cookies
```

Ne pas utiliser de labels pour le progrès normal comme `Ready`, `In Progress` ou `Done`.

Le progrès normal est géré dans le champ `Status` du GitHub Project.

---

## 15. Module labels

Utiliser un label module quand l’issue est liée à un module Transcendence.

Labels possibles :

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

Exemples :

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

Chaque issue doit être liée au bon milestone.

Milestones actuels :

```txt
M0 – Project setup
M1 – Local playable Pong
M2 – Auth + user profiles
M3 – Remote play + WebSockets
M4 – Tournament + chat
M5 – AI + blockchain
M6 – Final polish / Evaluation
```

Exemple :

```txt
Milestone: M0 – Project setup
```

---

## 17. Project

Chaque issue doit être ajoutée au projet :

```txt
Transcendence – Project Board
```

Après l’ajout au projet, remplir les champs :

| Field | Valeur à choisir |
|---|---|
| Status | `Backlog` par défaut |
| Owner | personne responsable |
| Priority | P0 / P1 / P2 / P3 |
| Area | zone principale |
| Module | module lié si pertinent |
| Size | S / M / L / XL |
| Target date | si connue |

Règle par défaut :

```txt
New issue → Backlog
```

Une issue ne passe en `Ready` que lorsqu’elle est claire et réellement prête à être commencée.

---

## 18. Size

Remplir le champ `Size`.

| Size | Signification |
|---|---|
| `S` | Petite tâche |
| `M` | Tâche normale |
| `L` | Grande tâche |
| `XL` | Trop grande, doit être découpée |

Règle :

```txt
Si une issue est XL, elle doit être découpée en plus petites issues.
```

---

## 19. Créer sa première issue étape par étape

### Étape 1 — Ouvrir le repository

Aller sur :

```txt
GitHub → Transcendence repository
```

### Étape 2 — Ouvrir Issues

Cliquer sur :

```txt
Issues
```

Puis :

```txt
New issue
```

### Étape 3 — Choisir un template

Choisir le bon template :

```txt
Feature
Bug
Documentation
```

Si aucun ne convient :

```txt
Blank issue
```

### Étape 4 — Écrire le titre

Utiliser :

```txt
[Area] Clear action
```

Exemple :

```txt
[Frontend] Create login page skeleton
```

### Étape 5 — Écrire la description

Utiliser cette structure :

```md
## Goal

## Context

## Acceptance criteria

- [ ] 
- [ ] 
- [ ] 
```

### Étape 6 — Ajouter l’assignee

Dans la sidebar de droite :

```txt
Assignees → choisir soi-même ou le teammate responsable
```

### Étape 7 — Ajouter les labels

Ajouter au minimum :

```txt
1 type label
1 area label
```

Exemple :

```txt
type:feature
area:frontend
priority:P1-high
module:web-frameworks
```

### Étape 8 — Ajouter le milestone

Choisir le bon milestone.

Exemple :

```txt
M0 – Project setup
```

### Étape 9 — Ajouter au project

Ajouter l’issue à :

```txt
Transcendence – Project Board
```

Puis remplir :

```txt
Status: Backlog
Owner: ton nom
Priority: P1 / P2 / etc.
Area: zone correcte
Module: module correct si pertinent
Size: S / M / L
```

### Étape 10 — Créer l’issue

Cliquer sur :

```txt
Create issue
```

---

## 20. Exemple d’issue pour chaque membre

### Christian

```txt
[Frontend] Create frontend navigation flow
```

Labels :

```txt
type:docs
area:frontend
area:docs
priority:P1-high
module:web-frameworks
```

Milestone :

```txt
M0 – Project setup
```

---

### Philippe

```txt
[Pong] Create basic Phaser Pong prototype
```

Labels :

```txt
type:feature
area:pong
priority:P1-high
module:web-based-game
```

Milestone :

```txt
M1 – Local playable Pong
```

---

### Dibran

```txt
[Infra] Create Docker Compose skeleton
```

Labels :

```txt
type:chore
area:infra
priority:P1-high
```

Milestone :

```txt
M0 – Project setup
```

---

### Leotrim

```txt
[Auth] Define User and Friends schema
```

Labels :

```txt
type:docs
area:auth
area:database
priority:P1-high
module:user-management
```

Milestone :

```txt
M0 – Project setup
```

---

### Jimmy

```txt
[Realtime] Research Go and Redis communication
```

Labels :

```txt
type:chore
area:realtime
area:backend
priority:P1-high
status:needs-decision
```

Milestone :

```txt
M0 – Project setup
```

---

## 21. Checklist avant de créer une issue

Avant de cliquer sur `Create issue`, vérifier :

```txt
[ ] Le titre est clair
[ ] L’issue a un Goal
[ ] L’issue a un Context
[ ] L’issue a des Acceptance criteria
[ ] Un Assignee est sélectionné
[ ] Au moins un type label est sélectionné
[ ] Au moins un area label est sélectionné
[ ] Un Milestone est sélectionné
[ ] L’issue est ajoutée au Project Board
[ ] Les champs du Project sont remplis si possible
```

---

## 22. Quand passer une issue en Ready

Une issue peut passer de `Backlog` à `Ready` seulement si :

```txt
La tâche est claire.
Les acceptance criteria sont définies.
Les dépendances sont connues.
La priorité est comprise.
Quelqu’un peut commencer à travailler dessus.
```

Si un de ces points manque, garder l’issue dans `Backlog`.

---

## 23. Quand une issue est Done

Une issue est terminée seulement si :

```txt
Les acceptance criteria sont complétées.
Le code ou la documentation est mergé si nécessaire.
La PR est review si nécessaire.
La CI passe si applicable.
Aucun nouveau blocage n’est introduit.
La documentation est mise à jour si nécessaire.
```

Ne pas mettre une issue en `Done` simplement parce que le travail a commencé.

---

## 24. Règle simple pour l’équipe

Utiliser les issues pour rendre le travail visible.

```txt
No issue = difficile à suivre.
No acceptance criteria = tâche floue.
No label = difficile à filtrer.
No assignee = pas de responsable.
No milestone = pas de planning.
```