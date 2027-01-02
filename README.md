<div align="center">

# Smart Interview

**Plateforme web de recrutement : offres d'emploi, présélection des CV et tests techniques**

![Next.js](https://img.shields.io/badge/Next.js-15.2-000000?logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-6-2D3748?logo=prisma&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3.4-06B6D4?logo=tailwindcss&logoColor=white)

<img src="docs/images/accueil.png" alt="Page d'accueil de Smart Interview" width="850">

</div>

## Sommaire

- [Présentation](#présentation)
- [Fonctionnalités](#fonctionnalités)
- [Aperçu](#aperçu)
- [Parcours d'une candidature](#parcours-dune-candidature)
- [Architecture](#architecture)
- [Installation](#installation)
- [Premiers pas](#premiers-pas)
- [API](#api)
- [Structure du projet](#structure-du-projet)
- [Limites connues](#limites-connues)
- [Auteurs](#auteurs)

## Présentation

Smart Interview réunit dans une même application les trois acteurs d'un recrutement : le directeur, le recruteur et le candidat. Le recruteur publie ses offres, le candidat dépose son CV et postule, puis la plateforme attribue un score à la candidature. Si ce score est suffisant, le candidat passe un QCM technique de 10 questions, corrigé automatiquement.

## Fonctionnalités

| Rôle | Ce qu'il peut faire |
|---|---|
| **Visiteur** | Consulter les offres actives, créer un compte candidat ou directeur |
| **Candidat** | Déposer un CV (PDF, DOC ou DOCX, 10 Mo maximum), postuler, passer les tests techniques, suivre ses candidatures et ses scores |
| **Recruteur** | Créer, modifier et supprimer ses offres, consulter les candidatures reçues, les scores et les CV |
| **Directeur** (`CEO`) | Gérer ses entreprises et ses recruteurs, suivre les statistiques globales |

Un recruteur peut être rattaché à plusieurs entreprises. Son compte est créé par un directeur, pas par la page d'inscription.

## Aperçu

Les captures utilisent des données fictives.

| Tableau de bord candidat | Test technique |
|:---:|:---:|
| <img src="docs/images/candidat.png" alt="Tableau de bord du candidat"> | <img src="docs/images/test-technique.png" alt="Question d'un test technique avec minuteur"> |
| **Offres du recruteur** | **Candidatures reçues** |
| <img src="docs/images/recruteur.png" alt="Liste des offres d'un recruteur"> | <img src="docs/images/candidatures.png" alt="Candidatures reçues pour une offre, avec les scores"> |
| **Tableau de bord directeur** | **Offres publiques** |
| <img src="docs/images/directeur.png" alt="Tableau de bord du directeur"> | <img src="docs/images/offres.png" alt="Page publique des offres d'emploi"> |

## Parcours d'une candidature

```mermaid
flowchart TD
    A["Le candidat dépose son CV"] --> B["Il postule à une offre"]
    B --> C{"Score CV ≥ 75 % ?"}
    C -- "Non" --> R["Candidature rejetée"]
    C -- "Oui" --> D["QCM de 10 questions"]
    D --> E{"Score test ≥ 60 % ?"}
    E -- "Non" --> R
    E -- "Oui" --> F["Candidature acceptée"]
```

- Un candidat ne peut postuler qu'une fois à chaque offre et ne dispose que d'une tentative par test.
- **Le score du CV est simulé dans cette version**, voir les [limites connues](#limites-connues).
- Les questions sont générées par l'API OpenAI (`gpt-3.5-turbo`). Si l'appel échoue, l'application utilise un questionnaire de secours intégré.

## Architecture

```mermaid
flowchart LR
    U["Navigateur<br/>React 19, shadcn/ui"] --> N["Next.js 15<br/>App Router et routes API"]
    N -- "NextAuth, JWT" --> N
    N -- "Prisma" --> P[("PostgreSQL")]
    N -- "QCM" --> O["API OpenAI"]
    N -- "CV" --> F["public/uploads/cv"]
```

| Couche | Technologies |
|---|---|
| Interface | React 19, Tailwind CSS, shadcn/ui (Radix UI), Lucide |
| Serveur | Next.js 15 (App Router), TypeScript |
| Authentification | NextAuth 4, sessions JWT, mots de passe hachés avec bcrypt |
| Données | PostgreSQL, Prisma 6 |
| IA | SDK OpenAI |

### Modèle de données

```mermaid
erDiagram
    User ||--o{ CompanyManager : "gère"
    Company ||--o{ CompanyManager : "est gérée par"
    Company ||--o{ JobOffer : "propose"
    User ||--o{ JobOffer : "crée"
    User ||--o{ Application : "dépose"
    JobOffer ||--o{ Application : "reçoit"
    Application ||--o| Test : "donne lieu à"
    User ||--o{ CVAnalysis : "possède"
```

## Installation

### Prérequis

- Node.js 18.18 ou plus récent, avec npm
- PostgreSQL
- Une clé API OpenAI

### 1. Cloner le dépôt et installer les dépendances

```bash
git clone https://github.com/mouadmoudid/smart-interview.git
cd smart-interview
npm ci --legacy-peer-deps
```

L'option `--legacy-peer-deps` est nécessaire, car `vaul` ne déclare pas encore React 19 comme version compatible.

### 2. Créer la base de données

```bash
createdb smart_interview
```

### 3. Configurer l'environnement

Créez un fichier `.env` à la racine :

```env
DATABASE_URL="postgresql://utilisateur:mot_de_passe@localhost:5432/smart_interview?schema=public"
NEXTAUTH_URL="http://localhost:3000"
NEXTAUTH_SECRET="une_longue_chaine_aleatoire"
OPENAI_API_KEY="votre_cle_openai"
```

| Variable | Rôle |
|---|---|
| `DATABASE_URL` | Connexion à PostgreSQL |
| `NEXTAUTH_URL` | Adresse de l'application |
| `NEXTAUTH_SECRET` | Signature des sessions, à générer par exemple avec `openssl rand -base64 32` |
| `OPENAI_API_KEY` | Génération des QCM. La variable doit être renseignée, sinon l'envoi d'une candidature échoue |

Le fichier `.env` est ignoré par Git. Ne le publiez jamais.

### 4. Créer les tables et le compte directeur

```bash
npx prisma generate
npx prisma db push
npx tsx prisma/seed.ts
```

### 5. Lancer l'application

```bash
npm run dev
```

L'application est disponible sur <http://localhost:3000>.

Pour une version de production :

```bash
npm run build
npm start
```

## Premiers pas

1. Connectez-vous avec le compte créé par le seed : `ceo@smart-interview.com` / `password123`. Changez ce mot de passe si l'application est accessible à d'autres personnes.
2. Créez une entreprise, puis un recruteur rattaché à cette entreprise.
3. Connectez-vous avec le compte du recruteur et publiez une offre.
4. Inscrivez-vous comme candidat, déposez un CV et postulez.

Les fichiers du dossier `scripts/` ont servi à ajouter des données de démonstration ou à faire évoluer la base. Ils ne sont pas nécessaires à l'installation.

## API

| Méthode | Route | Accès |
|---|---|---|
| `POST` | `/api/auth/signup` | Public |
| `POST` | `/api/auth/change-password` | Connecté |
| `GET` | `/api/job-offers/public` | Public |
| `GET`, `POST` | `/api/job-offers` | Directeur et recruteur en lecture, recruteur en création |
| `GET`, `PUT`, `DELETE` | `/api/job-offers/[id]` | Connecté en lecture, recruteur créateur ou directeur de l'entreprise en écriture |
| `POST` | `/api/job-offers/[id]/apply` | Candidat |
| `GET` | `/api/job-offers/[id]/applications` | Recruteur créateur ou directeur de l'entreprise |
| `GET` | `/api/job-offers/[id]/stats` | Recruteur créateur ou directeur de l'entreprise |
| `GET` | `/api/applications` | Candidat |
| `GET`, `PUT` | `/api/applications/[id]` | Connecté en lecture, recruteur créateur en écriture |
| `GET`, `POST` | `/api/applications/[id]/test` | Candidat concerné |
| `GET`, `POST` | `/api/candidate/cv` | Candidat |
| `GET` | `/api/candidate/cv/[userId]` | Connecté, un candidat ne voit que le sien |
| `GET` | `/api/candidate/stats` | Candidat |
| `GET` | `/api/recruiter/companies` | Recruteur |
| `GET` | `/api/ceo/overview` | Directeur |
| `GET`, `POST` | `/api/ceo/companies` | Directeur |
| `PUT`, `DELETE` | `/api/ceo/companies/[id]` | Directeur de l'entreprise |
| `GET`, `POST` | `/api/ceo/recruiters` | Directeur |
| `PUT`, `DELETE` | `/api/ceo/recruiters/[id]` | Directeur du recruteur |

## Structure du projet

```
smart-interview/
├── app/
│   ├── api/            # Routes API
│   ├── auth/           # Connexion et inscription
│   ├── dashboard/      # Tableau de bord selon le rôle
│   ├── jobs/           # Offres publiques
│   └── test/           # Passage du test technique
├── components/
│   ├── dashboards/     # Tableaux de bord candidat, recruteur et directeur
│   ├── layout/         # Barre de navigation, pied de page
│   └── ui/             # Composants shadcn/ui
├── lib/                # Authentification, Prisma, scoring et génération des tests
├── prisma/             # Schéma de la base et seed
├── scripts/            # Scripts de données ponctuels
├── docs/images/        # Captures de ce README
└── middleware.ts       # Protection du tableau de bord
```

## Limites connues

Ce projet est une démonstration et ne doit pas être mis en production en l'état.

- **Score du CV simulé** : le contenu du fichier n'est pas lu. Le score est calculé à partir de mots-clés trouvés dans le nom du candidat, son e-mail, le nom du fichier et l'analyse précédente, avec une part aléatoire et des règles de démonstration codées en dur. La prochaine étape est d'extraire le texte du CV et de l'analyser réellement.
- **Durée du test** : l'application annonce 30 minutes, mais le minuteur de la page est réglé sur 5 minutes. Cette durée n'est pas contrôlée côté serveur.
- **Réponses du test** : les bonnes réponses sont envoyées au navigateur avec les questions.
- **Fichiers** : l'accès aux CV doit être sécurisé, et leur stockage sorti du dossier `public`.
- **Qualité** : il n'y a pas de tests automatisés, et le build ignore les erreurs TypeScript et ESLint.

## Auteurs

Projet réalisé par Khayatti et Moudid ([@mouadmoudid](https://github.com/mouadmoudid)).
