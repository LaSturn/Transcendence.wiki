# Guide – Lier une issue à une Pull Request

## Projet Transcendence

Ce guide explique le workflow simple pour lier une issue GitHub à une Pull Request, assigner correctement les personnes, demander une review et suivre le statut dans le GitHub Project.

L’exemple utilisé ici est basé sur l’issue :

```txt
#12 – [Docs] Add issue creation guide
```

et la Pull Request :

```txt
#15 – Add issue creation guide (#12)
```

---

## 1. Objectif du workflow

Le but est de garder une trace claire entre :

```txt
la tâche à faire
↓
le travail réalisé
↓
la Pull Request
↓
la review
↓
le merge
↓
la fermeture de l’issue
```

Une issue sert à décrire le travail.

Une branche sert à faire le travail.

Une Pull Request sert à proposer le travail à l’équipe pour review.

---

## 2. Workflow global

```txt
Issue créée
↓
Branche dédiée créée
↓
Code ou documentation modifié
↓
Commit avec référence à l’issue
↓
Push de la branche
↓
Pull Request créée vers develop
↓
PR liée à l’issue avec Closes #...
↓
Reviewer assigné
↓
Assignee défini
↓
Labels / Project / Milestone ajoutés
↓
Status Project passé en In Review
↓
Review + approval
↓
Merge
↓
Issue fermée automatiquement ou manuellement
```

---

## 3. Différence entre issue, branche, commit et PR

| Élément | Rôle |
|---|---|
| **Issue** | Décrit la tâche à faire |
| **Branche** | Contient le travail lié à l’issue |
| **Commit** | Enregistre une étape de travail |
| **Pull Request** | Propose de merger le travail dans `develop` |
| **Review** | Contrôle par un autre membre de l’équipe |
| **Merge** | Intègre le travail validé dans la branche cible |

---

## 4. Étape 1 – Partir de `develop`

Avant de travailler sur une issue, partir de la branche `develop`.

```bash
git switch develop
git pull origin develop
```

Pourquoi ?

```txt
develop = branche d’intégration du projet
feature/docs/fix = branches de travail
```

On évite de travailler directement sur `main` ou `develop`.

---

## 5. Étape 2 – Créer une branche dédiée à l’issue

Créer une branche avec un nom clair.

Exemple pour l’issue #12 :

```bash
git switch -c docs/issue-creation-guide
```

Autres exemples :

```bash
git switch -c frontend/navigation-flow
git switch -c infra/docker-compose-skeleton
git switch -c auth/user-friends-schema
git switch -c pong/phaser-prototype
```

Règle simple :

```txt
1 issue importante = 1 branche dédiée
```

---

## 6. Étape 3 – Faire les modifications

Exemple :

```bash
mkdir -p docs
nano docs/ISSUE_GUIDELINES.md
```

Puis ajouter ou modifier le fichier nécessaire.

---

## 7. Étape 4 – Commit avec référence à l’issue

Après modification :

```bash
git status
git add docs/ISSUE_GUIDELINES.md
git commit -m "Add issue creation guide (#12)"
```

Le `#12` référence l’issue.

Cela crée un lien visible entre le commit et l’issue.

Important :

```txt
(#12) référence l’issue.
Closes #12 dans la PR indique que la PR doit fermer l’issue après merge.
```

---

## 8. Étape 5 – Push de la branche

Envoyer la branche sur GitHub :

```bash
git push -u origin docs/issue-creation-guide
```

Après le push, GitHub propose généralement :

```txt
Compare & pull request
```

---

## 9. Étape 6 – Créer la Pull Request

Sur GitHub, cliquer sur :

```txt
Compare & pull request
```

Vérifier les branches :

```txt
base: develop
compare: docs/issue-creation-guide
```

Cela veut dire :

```txt
Je veux merger docs/issue-creation-guide dans develop.
```

---

## 10. Titre de la Pull Request

Utiliser un titre clair.

Exemple :

```txt
Add issue creation guide (#12)
```

Le `#12` permet de voir rapidement que cette PR est liée à l’issue #12.

---

## 11. Description de la Pull Request

La description doit expliquer :

- l’issue liée ;
- ce qui a changé ;
- comment tester ou relire.

Exemple :

```md
## Linked issue

Closes #12

## What changed?

- Added `docs/ISSUE_GUIDELINES.md`
- Explained how to create issues, choose labels, milestones and project fields

## How to test

- Open the documentation file
- Check that the guide is understandable for the team
```

---

## 12. Comment lier la PR à l’issue

Dans la description de la PR, écrire :

```txt
Closes #12
```

Autres mots possibles :

```txt
Fixes #12
Resolves #12
```

Dans notre workflow, on utilise plutôt :

```txt
Closes #12
```

Effet attendu :

```txt
Quand la PR est mergée, l’issue #12 est fermée automatiquement.
```

Remarque :

Si GitHub ne ferme pas automatiquement l’issue après merge dans `develop`, on ferme l’issue manuellement après avoir vérifié que le travail est bien intégré.

---

## 13. Créer la PR

Quand le titre et la description sont prêts, cliquer sur :

```txt
Create pull request
```

La PR est maintenant ouverte.

---

## 14. Assignee vs Reviewer

Il ne faut pas confondre `Assignee` et `Reviewer`.

| Rôle | Signification |
|---|---|
| **Assignee** | Personne responsable du travail |
| **Reviewer** | Personne qui relit et valide la PR |

Exemple :

```txt
Assignee: Christian
Reviewer: Dibran ou Philippe
```

Dans le cas de l’issue #12 :

```txt
Assignee: LaSturn
Reviewer: sedto
```

---

## 15. Ajouter un assignee

Dans la page de la PR, à droite :

```txt
Assignees → ⚙️ → choisir la personne responsable
```

Pour une PR que tu as faite toi-même :

```txt
Assignee = toi
```

Exemple :

```txt
Assignee: LaSturn
```

---

## 16. Demander une review

Dans la page de la PR, à droite :

```txt
Reviewers → ⚙️ → choisir un teammate
```

Choisir une personne capable de relire la PR.

Exemples :

| Type de PR | Reviewer recommandé |
|---|---|
| Documentation GitHub / PM | Dibran ou Philippe |
| Frontend | Philippe ou un membre concerné |
| Infra | Dibran |
| Auth | Leotrim |
| Realtime / tournoi | Jimmy |
| Pong | Philippe |

Pour la PR #15 :

```txt
Reviewer: sedto
```

---

## 17. Ajouter les labels

Ajouter les labels adaptés à la PR.

Exemple pour une documentation GitHub :

```txt
type:docs
area:docs
area:project-management
```

Règle simple :

```txt
1 type label
1 ou 2 area labels
1 priority label si utile
1 module label si la PR concerne un module
```

Exemple complet :

```txt
type:docs
area:docs
area:project-management
priority:P1-high
```

---

## 18. Ajouter le milestone

Dans la sidebar de droite :

```txt
Milestone → M0 – Project setup
```

Le milestone indique dans quelle phase du projet cette PR s’inscrit.

Pour la PR #15 :

```txt
Milestone: M0 – Project setup
```

---

## 19. Ajouter la PR au Project Board

Dans la sidebar de droite :

```txt
Projects → Transcendence – Project Board
```

Ensuite, vérifier les champs du Project.

Pour une PR ouverte et prête à être relue :

```txt
Status: In Review
Owner: Christian
Priority: P1 ou P2
Area: Documentation / Project Management
Size: S ou M
```

Dans notre cas, si la PR est encore en `Backlog`, il faut la passer à :

```txt
Status: In Review
```

---

## 20. Statut recommandé selon l’avancement

| Moment | Status Project |
|---|---|
| Issue créée mais pas encore prête | `Backlog` |
| Issue claire et prête à commencer | `Ready` |
| Travail en cours sur une branche | `In Progress` |
| PR ouverte et en attente de review | `In Review` |
| PR mergée et travail terminé | `Done` |
| Travail bloqué | `Blocked` |

Pour une PR ouverte :

```txt
Status: In Review
```

---

## 21. Vérifier les checks

Dans la PR, regarder l’onglet ou la section :

```txt
Checks
```

Le workflow GitHub Actions doit être vert.

Exemple :

```txt
Checks: 1 passing
```

Si un check échoue :

```txt
Ne pas merger.
Lire l’erreur.
Corriger.
Commit + push à nouveau sur la même branche.
La PR se met à jour automatiquement.
```

---

## 22. Attendre l’approbation

Si la branche `develop` est protégée, GitHub peut afficher :

```txt
Awaiting approval
```

C’est normal.

Cela veut dire :

```txt
Au moins une review positive est nécessaire avant de merger.
```

Le reviewer doit ouvrir la PR, lire les changements, puis cliquer sur :

```txt
Review changes
Approve
Submit review
```

---

## 23. Après approval

Quand la PR est approuvée et que les checks sont verts :

```txt
Approval OK
Checks OK
```

Alors la PR peut être mergée.

Selon vos règles, ce peut être :

- la personne qui a créé la PR ;
- le reviewer ;
- le PM ;
- la personne responsable du module.

Pour l’instant, dans notre workflow simple :

```txt
La PR est mergée après approval + checks OK.
```

---

## 24. Après le merge

Après le merge :

1. Vérifier que l’issue liée est fermée.
2. Si elle ne s’est pas fermée automatiquement, la fermer manuellement.
3. Vérifier que le Project Board est à jour.
4. Vérifier que le statut est `Done`.
5. Supprimer la branche si GitHub le propose.

GitHub propose souvent :

```txt
Delete branch
```

On peut supprimer la branche après merge, car le travail est intégré dans `develop`.

---

## 25. Cas où l’issue ne se ferme pas automatiquement

Si l’issue #12 reste ouverte après merge :

1. Ouvrir l’issue #12.
2. Vérifier que la PR #15 est bien liée.
3. Ajouter un commentaire si nécessaire :

```txt
Implemented in PR #15.
```

4. Fermer manuellement l’issue.

C’est acceptable si le workflow GitHub ne ferme pas automatiquement l’issue à cause de la branche cible ou d’un réglage.

---

## 26. Exemple complet avec l’issue #12

### Issue

```txt
#12 – [Docs] Add issue creation guide
```

### Branche

```bash
docs/issue-creation-guide
```

### Commit

```bash
git commit -m "Add issue creation guide (#12)"
```

### Pull Request

```txt
#15 – Add issue creation guide (#12)
```

### Description PR

```md
## Linked issue

Closes #12

## What changed?

- Added `docs/ISSUE_GUIDELINES.md`
- Explained how to create issues, choose labels, milestones and project fields

## How to test

- Open the documentation file
- Check that the guide is understandable for the team
```

### Sidebar PR

```txt
Reviewer: sedto
Assignee: LaSturn
Labels: type:docs, area:docs, area:project-management
Project: Transcendence – Project Board
Project Status: In Review
Milestone: M0 – Project setup
```

### Résultat attendu

```txt
PR reviewée
PR approuvée
Checks verts
PR mergée dans develop
Issue #12 fermée
Project Board mis à jour
```

---

## 27. Checklist avant de créer la PR

```txt
[ ] Je suis parti de develop
[ ] J’ai créé une branche dédiée
[ ] J’ai fait un commit clair
[ ] Le commit mentionne l’issue avec (#numéro)
[ ] J’ai push la branche
[ ] La PR cible develop
[ ] La PR contient Closes #numéro
[ ] La description explique ce qui change
[ ] La description explique comment tester
```

---

## 28. Checklist après création de la PR

```txt
[ ] Reviewer ajouté
[ ] Assignee ajouté
[ ] Labels ajoutés
[ ] Milestone ajouté
[ ] PR ajoutée au Project Board
[ ] Project Status passé en In Review
[ ] Checks vérifiés
[ ] Message envoyé au reviewer si nécessaire
```

---

## 29. Message à envoyer au reviewer

Exemple simple :

```txt
J’ai ouvert la PR #15 pour l’issue #12 : guide de création d’issues GitHub.
Tu peux la relire quand tu as un moment et l’approuver si c’est OK ?
```

---

## 30. Résumé ultra court

```txt
Issue
→ branche
→ commit avec (#issue)
→ push
→ PR vers develop
→ description avec Closes #issue
→ reviewer
→ assignee
→ labels/project/milestone
→ status In Review
→ approval
→ merge
→ issue fermée
```

---

## 31. Règle simple pour l’équipe

```txt
Pas de travail important sans issue.
Pas de merge sans PR.
Pas de PR sans review.
Pas de PR floue sans description.
Pas de tâche terminée sans acceptance criteria validées.
```

Le but n’est pas d’être bureaucratique.

Le but est que chacun puisse comprendre :

```txt
ce qui a été fait,
pourquoi,
par qui,
dans quelle issue,
et dans quelle PR.
```