## 1. Routes de navigation React

Ces routes sont déclarées dans `App.tsx` et gérées par React Router, sans rechargement complet de la SPA.

| Route | Composant | Accès | Fonction |
| --- | --- | --- | --- |
| `/` | `HomePage` | Public | Accueil |
| `/login` | `LoginPage` | Public | Connexion |
| `/register` | `RegisterPage` | Public | Inscription |
| `/privacy-policy` | `PrivacyPolicyPage` | Public | Politique de confidentialité |
| `/terms-of-service` | `TermsOfServicePage` | Public | Conditions d'utilisation |
| `/dashboard` | `DashboardPage` | Privé | Tableau de bord |
| `/profile/:id` | `ProfilePage` | Privé | Profil utilisateur |
| `/friends` | `FriendsPage` | Privé | Gestion des amis |
| `/chat` | `ChatPage` | Privé | Messagerie |
| `/lobby` | `LobbyPage` | Privé | Sélection du mode de jeu |
| `/game/:id` | `GamePage` | Privé | Partie AI ou Online |
| `/game/online1v1` | `Online1v1Page` | Privé | Sélection du mode Online |
| `/tournaments` | `TournamentsPage` | Privé | Tournoi |
| `*` | `NotFoundPage` | Public | Page introuvable |

### Variantes de la route `/game/:id`

| URL concrète | Fonction |
| --- | --- |
| `/game/ai` | Solo contre Marvin |
| `/game/online` | Matchmaking aléatoire |
| `/game/online?room=ROOM42` | Salle privée |

Ces trois URL utilisent le même composant `GamePage`.

Toutes les routes privées passent par `ProtectedRoute`. Les routes `/lobby`, `/game/*` et `/tournaments` passent également par `GameOrientationGuard`.

## 2. Endpoints API REST

### Auth — Préfixe `/api/auth`

| Méthode | Endpoint | Fonction | Retour attendu |
| --- | --- | --- | --- |
| POST | `/api/auth/register` | Inscription | `AuthUser` |
| POST | `/api/auth/login` | Connexion | `AuthUser` |
| GET | `/api/auth/me` | Restauration de session | `AuthUser` ou absence de session |
| POST | `/api/auth/logout` | Déconnexion | Aucun contenu attendu |

### Users — Préfixe `/api/users`

| Méthode | Endpoint | Fonction | Retour attendu |
| --- | --- | --- | --- |
| GET | `/api/users/:userId` | Consulter un profil | `PublicUser` |
| GET | `/api/users?username=Bob` | Rechercher un utilisateur | `UserSearchResult` |
| PATCH | `/api/users/me` | Modifier username/email | `AuthUser` |
| PATCH | `/api/users/me/password` | Modifier le mot de passe | `AuthUser` |
| PATCH | `/api/users/me/avatar` | Envoyer un avatar | `AuthUser` |

L'upload d'avatar utilise `FormData`, contrairement aux autres modifications qui utilisent JSON.

### Friends — Préfixe `/api/friends`

| Méthode | Endpoint | Fonction | Retour attendu |
| --- | --- | --- | --- |
| GET | `/api/friends` | Liste des amis | `Friend[]` |
| GET | `/api/friends/requests` | Demandes reçues et envoyées | `FriendRequestsResponse` |
| GET | `/api/friends/status/:userId` | Vérifier une amitié | `FriendshipStatusResponse` |
| POST | `/api/friends/request/:userId` | Envoyer une demande | `Friendship` |
| PATCH | `/api/friends/accept/:userId` | Accepter une demande | `Friendship` |
| DELETE | `/api/friends/request/:userId` | Annuler ou refuser une demande | `void` |
| DELETE | `/api/friends/:userId` | Supprimer un ami | `void` |

### Blockchain — Préfixe `/blockchain`

| Méthode | Endpoint | Fonction | Retour attendu |
| --- | --- | --- | --- |
| GET | `/blockchain/tournaments/:tournamentId` | Consulter le résultat blockchain | `PendingTournamentResult` ou `RecordedTournamentResult` |

## 3. Connexions WebSocket

| Feature | Chemin de connexion | Technologie |
| --- | --- | --- |
| Chat | `/chat/socket.io` | Socket.IO |
| Game AI | `/game/ws?mode=ai` | WebSocket natif |
| Game Online | `/game/ws?mode=online` | WebSocket natif |
| Game Private | `/game/ws?mode=online&room=ROOM42` | WebSocket natif |
| Tournament | `/game/ws?mode=tournament` | WebSocket natif |

### Cycle de vie des connexions

| Feature | Ouverture | Fermeture |
| --- | --- | --- |
| Chat | Authentification | Logout ou démontage de la session Chat |
| Game | Initialisation de Phaser | Destruction du moteur |
| Tournament | Find Tournament | Fin/annulation de session ou sortie de la page |

## 4. Réutilisation des endpoints entre features

Certaines features ne possèdent pas leur propre API REST, mais réutilisent celles des autres.

| Feature | API REST utilisée | WebSocket |
| --- | --- | --- |
| Auth | Auth | Non |
| Users | Users, Friends | Non |
| Friends | Friends, Users | Non |
| Chat | Friends | Socket.IO |
| Notifications | Friends | Non |
| Game | Users, Friends | WebSocket natif |
| Tournament | Users, Friends, Blockchain | WebSocket natif |
| Blockchain | Blockchain | Non |

## 5. Préfixes configurés dans le proxy Vite

Dans `vite.config.ts`, les chemins suivants sont redirigés vers `https://localhost:8443`.

| Préfixe | Utilité | WebSocket activé |
| --- | --- | --- |
| `/api` | Auth, Users, Friends | Non |
| `/uploads` | Ressources uploadées, notamment avatars | Non |
| `/chat/socket.io` | Chat-service | Oui |
| `/game/ws` | Game-service | Oui |
| `/blockchain` | Blockchain-service | Non |
| `/game/health` | Endpoint de santé Game-service | Non |

## 6. Synthèse globale

- **React Router** : navigation entre les pages.
- **API REST** : consultation et modification des données.
- **WebSocket** : communication bidirectionnelle en temps réel.
- **Proxy Vite** : redirection des requêtes vers les services en développement.
