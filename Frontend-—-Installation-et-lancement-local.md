# Frontend — Installation et lancement local

Le frontend utilise **React + TypeScript + Vite**. Il se trouve dans le dossier `frontend/`.

## Prérequis

Vérifier que Node.js et npm sont installés :

```bash
node --version
npm --version
```

## 1. Récupérer la dernière version du projet

Depuis le dépôt local :

```bash
git switch develop
git pull origin develop
```

## 2. Aller dans le dossier frontend

```bash
cd frontend
```

## 3. Installer les dépendances

À faire lors du premier lancement ou lorsque `package.json` a été modifié :

```bash
npm install
```

Cette commande crée notamment le dossier local `node_modules/`.

## 4. Lancer le frontend

```bash
npm run dev
```

Vite affiche ensuite une adresse similaire à :

```
http://localhost:5173
```

Ouvrir cette adresse dans Google Chrome.

## 5. Arrêter le serveur

Dans le terminal où le frontend fonctionne :

```
Ctrl + C
```

## Commandes utiles

```bash
npm run dev      # Lancer le serveur de développement
npm run build    # Vérifier que le frontend compile
npm run lint     # Vérifier les erreurs de code
npm run preview  # Tester le build de production
```

## En cas de problème

Réinstaller les dépendances :

```bash
rm -rf node_modules
npm install
npm run dev
```

Vérifier également que la commande est exécutée depuis le dossier :

```
Transcendence/frontend
```