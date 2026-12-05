<div align="center">

# Guitar Practice Cloud

**Le cloud qui manque à votre ampli : vos backing tracks, importées, rangées et écoutées dans le navigateur.**

![Angular 22](https://img.shields.io/badge/Angular-22-1f6f5a)
![Express 5](https://img.shields.io/badge/Express-5-1f6f5a)
![MongoDB Atlas](https://img.shields.io/badge/MongoDB-Atlas-1f6f5a)
![Tests 36 réussis](https://img.shields.io/badge/tests-36%20r%C3%A9ussis-1f6f5a)

</div>

Espace cloud d'une application de travail de la guitare : comptes utilisateurs, profil, et bibliothèque personnelle de fichiers audio (import, liste paginée, écoute, suppression).

> [!NOTE]
> Travaux pratiques 1 à 3 du module de développement web du **M1 MIAGE** (Université Côte d'Azur, SMUAGE07), enseignant M. Buffa. Le rendu est sur la branche `tp3-reliability`, aux étiquettes `rendu-1-2-3`, `rendu-1-2-3-v2` et `rendu-1-2-3-v3` (ce README).

<div align="center">
  <img src="docs/images/lecture.png" alt="Bibliothèque de backing tracks : formulaire d'import à gauche, cards des pistes à droite, lecteur en bas avec le morceau en cours" width="820">
</div>

<details>
<summary>Plus de captures : connexion, upload en cours, suppression, profil</summary>

| Connexion | Upload en cours |
|---|---|
| ![Formulaire de connexion : email, mot de passe, bouton « Se connecter »](docs/images/connexion.png) | ![Upload en cours : barre de progression à 6 %, contrôles désactivés](docs/images/upload-progression.png) |
| **Confirmation de suppression** | **Profil** |
| ![Card d'une piste avec la question « Supprimer Accords barrés ? », boutons « Oui, supprimer » et « Annuler »](docs/images/suppression-confirmation.png) | ![Page Mon profil : nom, email, date d'inscription, champ « Nouveau nom »](docs/images/profil.png) |

</details>

<sub>Captures faites en local avec le compte de démonstration et une base temporaire.</sub>

## Sommaire

- [Livrables par TP](#livrables-par-tp)
- [Fonctionnalités](#fonctionnalités)
- [Démarrage rapide](#démarrage-rapide)
- [Architecture](#architecture)
- [Contrat d'API](#contrat-dapi)
- [Sécurité](#sécurité)
- [Tests et qualité](#tests-et-qualité)
- [Choix techniques](#choix-techniques)
- [Limites connues](#limites-connues)
- [Organisation du dépôt](#organisation-du-dépôt)
- [Documentation complémentaire](#documentation-complémentaire)
- [Mainteneur](#mainteneur)
- [Remerciements](#remerciements)
- [Licence](#licence)

## Livrables par TP

Chaque livrable demandé par les sujets, et où le trouver.

### TP1 : authentification et profil ([sujet](SUJET_ETUDIANT_TP1.md))

| Livrable | Où le trouver |
|---|---|
| Code frontend complété | Formulaires réactifs validés, déconnexion, gestion du `401`, jeton limité à `/api`, profil modifiable : `frontend-starter/src/app/` |
| Schéma annoté du flux de connexion | [docs/tp1/login-flow.md](docs/tp1/login-flow.md) |
| Capture Network d'une requête d'authentification | [docs/tp1/checkpoint.md](docs/tp1/checkpoint.md), captures dans [docs/tp1/img/](docs/tp1/img/) (connexion `200`, mauvais mot de passe `401`, `PUT /api/users/me`) |
| Différence entre Signal et `localStorage` | [docs/tp1/signal-vs-localstorage.md](docs/tp1/signal-vs-localstorage.md) |
| Rapport d'usage de l'IA | [RAPPORT_IA_MODELE.md](RAPPORT_IA_MODELE.md), missions 0 et 1 ; cartographie et réponses : [mission0](docs/tp1/mission0.md), [mission1](docs/tp1/mission1.md) |

### TP2 : bibliothèque, upload et lecture ([sujet](SUJET_ETUDIANT_TP2.md))

| Livrable | Où le trouver |
|---|---|
| Code frontend complété | Pagination serveur, contrôles et états d'upload, lecteur : `frontend-starter/src/app/components/tracks-page/` |
| Cards de bibliothèque lisibles | Capture ci-dessus ; cards responsives et accessibles (titre, nom d'origine, format, taille, date) |
| Network de la pagination ou de l'upload | [docs/tp2/checkpoint.md](docs/tp2/checkpoint.md) : relevé écrit de la pagination, de l'upload multipart et d'une erreur `400` |
| Lecture audio authentifiée | Capture ci-dessus ; [docs/tp2/checkpoint.md](docs/tp2/checkpoint.md), sections 4 et 5 (flux audio, piste lisible par son seul propriétaire) |
| Choix de `Blob` et `ObjectURL` | [docs/tp2/analyse.md](docs/tp2/analyse.md), mission 3 |
| Mémoire, buffering et streaming | [docs/tp2/analyse.md](docs/tp2/analyse.md), « Questions sur la mémoire, le buffering et le streaming » |

### TP3 : fiabilisation ([sujet](SUJET_ETUDIANT_TP3.md))

| Livrable | Où le trouver |
|---|---|
| Suppression fonctionnelle | Confirmation, état d'attente, SnackBar (capture ci-dessus) ; testée dans `tracks-page.spec.ts` |
| Progression d'upload | Pourcentage, contrôles désactivés, transport `withXhr()` (capture ci-dessus) |
| Au moins trois tests frontend | 26 tests : service, intercepteur, guard, page des pistes |
| Rapport de tests, attendu et observé | [docs/tp3/rapport-tests.md](docs/tp3/rapport-tests.md), avec la vérification par mutation |
| Network d'une suppression et d'un upload | [docs/tp3/rapport-tests.md](docs/tp3/rapport-tests.md), « Relevé réseau » (relevé par script, sans aucune valeur de jeton) |
| `npm run build` exécuté | Réussi, bundle initial 437,8 Ko ([rapport de tests](docs/tp3/rapport-tests.md#commandes)) |
| Rapport IA | [RAPPORT_IA_MODELE.md](RAPPORT_IA_MODELE.md), section TP3 |

## Fonctionnalités

| Domaine | Fonctionnalités |
|---|---|
| Comptes | Inscription, connexion, déconnexion ; formulaires réactifs avec validation et messages d'erreur accessibles |
| Session | JWT valable 2 h, conservé dans un Signal et dans `localStorage` ; retour automatique vers `/login` sur une réponse `401` |
| Profil | Lecture et modification du nom (`/api/users/me`) |
| Bibliothèque | Liste paginée côté serveur, cards responsives et accessibles |
| Upload | Contrôles avant envoi (type, taille), progression en pourcentage, états `idle`, `uploading`, `success`, `error`, protection contre la double soumission |
| Lecture | Lecture authentifiée par `Blob` et `ObjectURL`, morceau en cours affiché, erreurs audio explicites, `ObjectURL` libérée |
| Suppression | Confirmation, état d'attente, SnackBar ; piste déjà supprimée ou appartenant à un autre utilisateur gérée |

## Démarrage rapide

**Prérequis** : Node.js 22.22.3 ou plus récent (exigé par Angular CLI 22), un compte MongoDB Atlas ([ATLAS_SETUP.md](ATLAS_SETUP.md)), Git.

```bash
# 1. Le backend, sur http://localhost:3000
cd backend
cp .env.example .env     # puis renseigner MONGODB_URI et JWT_SECRET
npm install
npm start

# 2. Le frontend, sur http://localhost:4200 (dans un second terminal)
cd frontend-starter
npm install
npm start
```

Compte de démonstration, créé au premier démarrage du backend (usage local uniquement) : `demo@example.com` / `Demo1234!`.

<details>
<summary>Variables d'environnement et commandes</summary>

| Variable (`backend/.env`) | Rôle |
|---|---|
| `MONGODB_URI` | URI de connexion MongoDB Atlas |
| `JWT_SECRET` | Secret de signature des jetons : une longue valeur aléatoire, propre à votre machine |
| `PORT` | Port d'écoute (3000 par défaut) |

| Commande | Dossier | Effet |
|---|---|---|
| `npm start` | `backend/` | Démarre l'API avec `.env` ; vérifier <http://localhost:3000/api/health> |
| `npm test` | `backend/` | Tests backend (`node --test`) |
| `npm start` | `frontend-starter/` | Serveur de développement ; le proxy (`proxy.conf.json`) renvoie `/api` vers le port 3000 |
| `npm test` | `frontend-starter/` | Tests frontend (`ng test --watch=false`) |
| `npm run build` | `frontend-starter/` | Build de production |

</details>

> [!IMPORTANT]
> Ne versionnez jamais `backend/.env` : il contient l'URI de votre base et le secret des jetons. Seul `.env.example` est dans le dépôt.

<details>
<summary>Dépannage</summary>

| Symptôme | Cause probable | Solution |
|---|---|---|
| « Serveur injoignable » dans l'interface | Backend arrêté ou port différent | Démarrer le backend ; adapter `target` dans `frontend-starter/proxy.conf.json` |
| `MONGODB_URI manque dans backend/.env` | `.env` absent ou incomplet | `cp .env.example .env`, puis renseigner les variables |
| Échec de connexion avec une URI `mongodb+srv://` | Résolution DNS des enregistrements SRV bloquée par le réseau | Utiliser la forme standard `mongodb://` fournie par Atlas |
| `ng` refuse de démarrer | Version de Node trop ancienne | Installer Node 22.22.3 ou plus récent |
| Progression d'upload bloquée à 0 % | Transport `fetch` sans `withXhr()` | Vérifier `provideHttpClient(withXhr(), …)` dans `main.ts` |

</details>

## Architecture

```mermaid
flowchart LR
    subgraph Navigateur
        C[Composant] --> S[Service]
        S --> H[HttpClient]
        H --> I1[authInterceptor]
        I1 --> I2[errorInterceptor]
    end
    I2 -->|/api, proxy de dev :4200 vers :3000| E
    subgraph Serveur
        E[Express] --> A[middleware auth JWT]
        A --> R[Routes]
        R --> M[Mongoose]
    end
    M --> DB[(MongoDB Atlas)]
    R --> D[(Disque : data/uploads)]
```

- Angular ne dialogue jamais directement avec MongoDB.
- MongoDB conserve les utilisateurs et les métadonnées des pistes ; les octets des fichiers audio restent sur le disque du serveur.
- Un composant n'appelle jamais `HttpClient` : il passe par un service (`AuthService`, `TrackService`).
- Le guard Angular améliore l'ergonomie mais ne sécurise rien : la vérification réelle du JWT et du propriétaire de la piste est faite par le backend.

| Couche | Technologies |
|---|---|
| Frontend | Angular 22 (composants standalone, Signals, Reactive Forms, `inject()`, `@if` et `@for`), Angular Material (SnackBar), RxJS |
| Backend | Node.js (ESM), Express 5, Mongoose 9, Multer 2, jsonwebtoken, bcryptjs |
| Base de données | MongoDB Atlas |
| Tests | Vitest et jsdom (frontend), `node --test` (backend) |

## Contrat d'API

Base : `/api`. Sauf `health`, l'inscription et la connexion, chaque requête porte `Authorization: Bearer <jeton>`. Détail complet : [API_CONTRACT.md](API_CONTRACT.md).

| Méthode | Route | Accès | Corps ou paramètres | Réponse |
|---|---|---|---|---|
| GET | `/health` | public | | `200 { status: "ok" }` |
| POST | `/auth/register` | public | `{ name, email, password }` | `201 { token, user }` |
| POST | `/auth/login` | public | `{ email, password }` | `200 { token, user }` |
| GET | `/users/me` | JWT | | `200 User` |
| PUT | `/users/me` | JWT | `{ name }` | `200 User` |
| GET | `/tracks?page=1&limit=5` | JWT | `page`, `limit` (20 au plus) | `200 { items, page, limit, total, pages }` |
| POST | `/tracks` | JWT | multipart : `audio`, `title` | `201 Track` |
| GET | `/tracks/:id/audio` | JWT, propriétaire | | flux audio |
| DELETE | `/tracks/:id` | JWT, propriétaire | | `204` |

Codes d'erreur : `400` validation, `401` authentification, `404` ressource inconnue (y compris la piste d'un autre utilisateur), `409` email déjà utilisé. Formats audio : MP3, WAV, OGG, M4A, 25 Mo au plus.

## Sécurité

| Mesure | Où |
|---|---|
| Mots de passe hachés avec bcrypt, jamais stockés en clair ni renvoyés (`select: false`, `toPublic()`) | `backend/src/models/User.js` |
| JWT signé, expiration 2 h, vérifié à chaque requête protégée | middleware `auth`, `backend/src/app.js` |
| Même message pour un email inconnu et un mauvais mot de passe (pas d'énumération de comptes) | route `/auth/login` |
| Filtrage par propriétaire : `ownerId` issu du jeton, jamais d'un paramètre client ; une piste d'autrui donne `404` | routes `/tracks` |
| Mise à jour du profil limitée au champ `name`, sur l'identité du jeton | route `PUT /users/me` |
| Upload : 25 Mo au plus, types MIME contrôlés, nom de stockage généré (UUID), fichier nettoyé en cas d'échec | Multer et route `POST /tracks` |
| Jeton envoyé uniquement aux requêtes `/api/`, jamais à une autre origine | `auth.interceptor.ts`, testé |
| Une réponse `401` hors `/api/auth/` déconnecte et renvoie vers `/login` | `error.interceptor.ts` |
| Aucun secret dans le dépôt ; aucun mot de passe ni jeton dans les journaux | `.gitignore`, journaux |
| Validation côté Angular pour l'ergonomie, revalidation systématique côté backend | formulaires et routes |

## Tests et qualité

| Suite | Résultat |
|---|---|
| Frontend (`npm test`) | 26 tests réussis : service, intercepteur, guard, page des pistes |
| Backend (`npm test`) | 10 tests réussis : santé, schéma, contrat et sécurité (`401`, JWT invalide ou expiré, upload sans fichier, type MIME refusé) |
| Build (`npm run build`) | réussi, bundle initial 437,8 Ko |

- Aucun test ne dépend d'un backend ni de MongoDB : `HttpTestingController` remplace le réseau côté frontend ; côté backend, les cas choisis se terminent avant tout accès à la base.
- **Vérification par mutation** : le code a été cassé volontairement, un défaut à la fois, et le test prévu a bien échoué (tableau dans le [rapport de tests](docs/tp3/rapport-tests.md)).
- **Essais dans un navigateur réel** (Edge, vrai backend, vraie base) : ils ont révélé un défaut invisible aux tests. `HttpClient` utilise `fetch` par défaut, qui ne rapporte pas la progression d'un envoi ; `withXhr()` dans `main.ts` le corrige.
- Non automatisés : la pagination avec `page` et `limit`, et l'accès à la piste d'un autre utilisateur (il faut une base). Vérifiés par requêtes réelles : [docs/tp2/checkpoint.md](docs/tp2/checkpoint.md).

## Choix techniques

- **Signal et `localStorage` ensemble** : le Signal rend l'interface réactive, `localStorage` garde la session après un rechargement ; `currentUser` n'est qu'un Signal, rechargé depuis `/api/users/me` ([détail](docs/tp1/signal-vs-localstorage.md)).
- **`Blob` et `ObjectURL` pour la lecture** : une URL placée dans `<audio src>` n'enverrait pas l'en-tête `Authorization`. Le fichier passe donc par `HttpClient` (et l'intercepteur), puis il est lu localement ; l'`ObjectURL` est révoquée pour libérer la mémoire.
- **Pagination côté serveur** : chaque changement de page est une requête `GET /api/tracks?page=…&limit=…` ; la bibliothèque n'est jamais chargée entièrement pour être découpée dans Angular.
- **`withXhr()`** : nécessaire pour obtenir les événements de progression d'un envoi.
- **Intercepteurs fonctionnels** : la règle est écrite une seule fois et s'applique à toutes les requêtes.

## Limites connues

- Le JWT est dans `localStorage` : une faille XSS pourrait le lire. Acceptable ici (jeton de 2 h, projet pédagogique) ; un cookie `httpOnly` serait l'alternative, avec ses propres risques (CSRF).
- Pas de jeton de rafraîchissement : à l'expiration, l'utilisateur se reconnecte.
- Sans `JWT_SECRET` dans l'environnement, le backend retombe sur un secret de développement : toujours le définir.
- CORS ouvert à toutes les origines dans le backend fourni ; à restreindre en production.
- Fichiers audio sur le disque du serveur : pas adapté à plusieurs instances sans stockage partagé.

## Organisation du dépôt

```text
backend/                  API Node ESM : Express, Mongoose, Multer, JWT
  src/app.js              createApp() : middlewares, routes, gestionnaire d'erreurs
  src/server.js           connexion MongoDB, compte de démonstration, port
  src/models/             User.js, Track.js
  test/                   api.test.js, contract.test.js
frontend-starter/         Angular 22
  src/main.ts             bootstrap, routeur, HttpClient (withXhr, intercepteurs)
  src/app/routes.ts       routes (profile et tracks protégées par authGuard)
  src/app/components/     app, login-page, register-page, profile-page, tracks-page
  src/app/shared/         services, interceptors, guards, models, utils, validators
docs/                     livrables par TP (tp1, tp2, tp3) et captures (images)
```

| Branche | Contenu |
|---|---|
| `tp1-auth` | TP1 |
| `tp2-library` | TP1 et TP2 |
| `tp3-reliability` | TP1, TP2 et TP3 : la version rendue |
| `main` | La même que `tp3-reliability` |

Un commit par étape, messages en français préfixés (`feat`, `fix`, `refactor`, `test`, `docs`). Le backend n'est pas modifié pour les missions obligatoires (seule exception : les tests facultatifs de `backend/test/`) et le contrat HTTP reste inchangé.

## Documentation complémentaire

- Sujets : [TP1](SUJET_ETUDIANT_TP1.md), [TP2](SUJET_ETUDIANT_TP2.md), [TP3](SUJET_ETUDIANT_TP3.md)
- [API_CONTRACT.md](API_CONTRACT.md) : endpoints, formats, erreurs
- [ATLAS_SETUP.md](ATLAS_SETUP.md) : création de la base MongoDB Atlas
- [RAPPORT_IA_MODELE.md](RAPPORT_IA_MODELE.md) : usage de l'assistant IA, mission par mission, avec preuves
- [AGENTS.md](AGENTS.md) : contexte, règles et journal des missions pour les assistants IA
- [CONSEILS_POUR_UTIISER_ASSISTANT_AI.md](CONSEILS_POUR_UTIISER_ASSISTANT_AI.md) : consignes du cours
- Consignes techniques : [frontend-starter/best-practices.md](frontend-starter/best-practices.md), [backend/best-practices.md](backend/best-practices.md)

Les fichiers de `frontend-starter/fichiers-audio-de-test/` sont des fixtures fournies pour les essais. Aucun fichier uploadé, dossier `node_modules`, fichier `.env` ou identifiant local n'est versionné.

## Mainteneur

Abdellah Jebar, M1 MIAGE, Université Côte d'Azur.

## Remerciements

- M. Michel Buffa, pour le projet de départ (backend, squelette Angular), les sujets des TP et le contrat d'API.
- [standard-readme](https://github.com/RichardLitt/standard-readme) pour la structure de ce fichier.

## Licence

Aucune licence n'est déclarée, ni dans ce dépôt ni dans le dépôt d'origine : par défaut, tous droits réservés à leurs auteurs. Le code est partagé dans le cadre du cours.
