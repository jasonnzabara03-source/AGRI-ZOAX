# 🌱🦁💻 AGRI-ZOAX

**L'intelligence agricole symbiotique au service de la Souveraineté Alimentaire**

[![Licence](https://img.shields.io/badge/Licence-MIT-green.svg)](LICENSE)
[![Statut](https://img.shields.io/badge/Statut-En%20développement-yellow)]()
[![Node.js](https://img.shields.io/badge/Node.js-18+-green.svg)]()
[![React Native](https://img.shields.io/badge/React%20Native-0.71+-blue.svg)]()

## 🎯 Mission

AGRI-ZOAX connecte intelligemment le végétal, l'animal et la technologie pour créer des écosystèmes agricoles symbiotiques qui renforcent la souveraineté alimentaire des communautés.

## 🌍 Problème résolu

À Bukavu, 60% des légumes sont importés du Rwanda. Notre agriculture est fragmentée : producteurs végétaux et animaux isolés.

## 💡 Solution

Plateforme digitale connectant :
- 🌿 **AGRI** : Producteurs végétaux (cultures)
- 🦁 **ZOA** : Éleveurs (animaux)
- 💻 **X** : Intelligence croisée (algorithmes)

## 📊 Impact (12 piliers)

| Pilier | Objectif |
|--------|----------|
| Sécurité alimentaire | -50% d'importations |
| Croissance économique | +30% revenus |
| Santé | Légumes nutritifs pour tous |
| Emplois | 100+ créations |
| Eau | -25% consommation |
| Biodiversité | Conservation locale |
| Climat | -40% émissions carbone |
| Innovation | Technologie adaptée |
| Numérisation | Accès digital |
| Genre | 50% femmes impliquées |
| Jeunesse | Formation de talents |
| Durabilité | Modèle pérenne |

## 🚀 Projet pilote

**Sukuma Wiki Bukavu**
- Introduction d'une culture innovante
- 10 agriculteurs pionniers
- Documentation complète

## 🛠️ Stack technique

- **Mobile** : React Native
- **Backend** : Node.js + Express + TypeScript
- **Database** : PostgreSQL
- **USSD** : Protocole adapté zones rurales
- **API** : REST + GraphQL
- **Authentication** : JWT
- **Deployment** : Docker + CI/CD

## 📁 Structure du projet

```
AGRI-ZOAX/
├── backend/                    # API Node.js + Express
│   ├── src/
│   │   ├── controllers/        # Logique métier
│   │   ├── models/             # Schémas de données
│   │   ├── routes/             # Définition des endpoints
│   │   ├── middleware/         # Authentification, validation
│   │   ├── services/           # Logique applicative
│   │   ├── utils/              # Utilitaires
│   │   └── index.ts            # Point d'entrée
│   ├── tests/                  # Tests unitaires
│   ├── .env.example            # Variables d'environnement
│   ├── Dockerfile              # Configuration Docker
│   ├── package.json
│   └── tsconfig.json
│
├── mobile/                     # App React Native
│   ├── src/
│   │   ├── screens/            # Écrans de l'app
│   │   ├── components/         # Composants réutilisables
│   │   ├── services/           # Services API
│   │   ├── navigation/         # Navigation
│   │   ├── assets/             # Images, polices
│   │   ├── utils/              # Fonctions utilitaires
│   │   └── App.tsx             # Point d'entrée
│   ├── app.json                # Configuration Expo
│   └── package.json
│
├── ussd/                       # Service USSD
│   ├── src/
│   │   ├── handlers/           # Gestionnaires USSD
│   │   ├── services/           # Services métier
│   │   └── index.ts
│   ├── package.json
│   └── Dockerfile
│
├── docs/                       # Documentation
│   ├── ARCHITECTURE.md         # Architecture globale
│   ├── API.md                  # Documentation API
│   ├── USSD.md                 # Guide USSD
│   ├── DATABASE.md             # Schéma base de données
│   └── DEPLOYMENT.md           # Guide de déploiement
│
├── scripts/                    # Scripts utilitaires
│   ├── setup.sh
│   ├── migrate-db.sh
│   └── seed-db.sh
│
├── docker-compose.yml          # Orchestration services
├── .gitignore
├── LICENSE
└── README.md
```

## 📋 Table des matières

- [Installation](#installation)
- [Démarrage rapide](#démarrage-rapide)
- [Configuration](#configuration)
- [Architecture](#architecture)
- [API Documentation](#api-documentation)
- [Utilisation](#utilisation)
- [Tests](#tests)
- [Contribution](#contribution)
- [Licence](#licence)
- [Ressources](#ressources)

## 🚀 Installation

### Prérequis

- **Node.js** 18+
- **npm** ou **yarn**
- **PostgreSQL** 14+
- **Docker** (recommandé)
- **Git**

### Installation locale

1. **Cloner le repository**
   ```bash
   git clone https://github.com/jasonnzabara03-source/AGRI-ZOAX.git
   cd AGRI-ZOAX
   ```

2. **Installer les dépendances backend**
   ```bash
   cd backend
   npm install
   ```

3. **Configurer les variables d'environnement**
   ```bash
   cp .env.example .env
   # Éditer .env avec vos paramètres
   ```

4. **Créer la base de données**
   ```bash
   npm run migrate
   npm run seed
   ```

5. **Lancer le backend**
   ```bash
   npm run dev
   ```

6. **Installer les dépendances mobile**
   ```bash
   cd ../mobile
   npm install
   ```

7. **Lancer l'application mobile**
   ```bash
   npm start
   ```

### Installation avec Docker

```bash
docker-compose up -d
```

Cela démarre :
- PostgreSQL
- Backend API
- Service USSD

## ⚡ Démarrage rapide

### Backend

```bash
cd backend
npm install
npm run dev
```

L'API sera disponible sur `http://localhost:3000`

### Mobile

```bash
cd mobile
npm install
npm start
```

### USSD

```bash
cd ussd
npm install
npm run dev
```

## ⚙️ Configuration

### Variables d'environnement (backend/.env)

```env
# Base de données
DATABASE_URL=postgresql://user:password@localhost:5432/agri_zoax

# Serveur
PORT=3000
NODE_ENV=development

# JWT
JWT_SECRET=your_jwt_secret_key
JWT_EXPIRY=7d

# USSD
USSD_API_URL=http://localhost:3001
USSD_API_KEY=your_ussd_key

# Email
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=your_email@gmail.com
SMTP_PASSWORD=your_password

# AWS S3 (pour les images)
AWS_ACCESS_KEY_ID=
AWS_SECRET_ACCESS_KEY=
AWS_REGION=us-east-1
AWS_BUCKET_NAME=agri-zoax
```

## 🏗️ Architecture

### Architecture générale

```
┌─────────────────────────────────────────────┐
│          Applications Mobiles               │
│   (React Native - iOS/Android)              │
└────────────────┬────────────────────────────┘
                 │
     ┌───────────┴───────────┐
     │                       │
     ▼                       ▼
┌──────────────┐      ┌─────────────┐
│  HTTP/REST   │      │  USSD/HTTP  │
└──────────────┘      └─────────────┘
     │                       │
     └───────────┬───────────┘
                 │
     ┌───────────▼────────────┐
     │   Backend API          │
     │  (Node.js + Express)   │
     └───────────┬────────────┘
                 │
     ┌───────────┴──────────────┬─────────────┐
     │                          │             │
     ▼                          ▼             ▼
┌──────────────┐       ┌──────────────┐  ┌─────────┐
│ PostgreSQL   │       │    Redis     │  │ S3/Blob │
│ Database     │       │   Cache      │  │ Storage │
└──────────────┘       └──────────────┘  └─────────┘
```

### Flux de données

1. **Producteur** utilise l'app mobile ou USSD
2. **Authentification** via JWT
3. **Requête** envoyée au backend API
4. **Logique métier** traitée par les services
5. **Données** stockées en PostgreSQL
6. **Cache** (Redis) pour les performances
7. **Réponse** retournée à l'utilisateur

## 📚 API Documentation

### Endpoints principaux

#### Authentification
- `POST /api/auth/register` - Inscription utilisateur
- `POST /api/auth/login` - Connexion
- `POST /api/auth/refresh` - Renouveler token
- `POST /api/auth/logout` - Déconnexion

#### Producteurs (Agri)
- `GET /api/agri/products` - Liste des cultures
- `POST /api/agri/products` - Créer une culture
- `GET /api/agri/products/:id` - Détails d'une culture
- `PUT /api/agri/products/:id` - Mettre à jour
- `DELETE /api/agri/products/:id` - Supprimer

#### Éleveurs (Zoa)
- `GET /api/zoa/animals` - Liste des animaux
- `POST /api/zoa/animals` - Créer un animal
- `GET /api/zoa/animals/:id` - Détails
- `PUT /api/zoa/animals/:id` - Mettre à jour
- `DELETE /api/zoa/animals/:id` - Supprimer

#### Symbiose (X)
- `GET /api/symbiosis/matches` - Trouver des associations
- `POST /api/symbiosis/partnerships` - Créer un partenariat
- `GET /api/symbiosis/partnerships` - Liste des partenariats

Voir [API.md](docs/API.md) pour la documentation complète.

## 💻 Utilisation

### Par un producteur de culture

1. Télécharger l'app mobile
2. S'inscrire avec ses informations
3. Créer une fiche de sa culture
4. Consulter les éleveurs compatibles
5. Proposer une symbiose

### Via USSD

Pour les zones sans données suffisantes :

```
Menu AGRI-ZOAX
1. Enregistrement
2. Consulter mes cultures
3. Ajouter une culture
4. Trouver des partenaires
5. Historique de ventes
```

## 🧪 Tests

### Tests unitaires backend

```bash
cd backend
npm run test
```

### Tests d'intégration

```bash
npm run test:integration
```

### Coverage

```bash
npm run test:coverage
```

### Tests mobiles

```bash
cd mobile
npm run test
```

## 👥 Contribution

Les contributions sont les bienvenues ! Voici comment participer :

1. **Fork** le repository
2. **Créer une branche** : `git checkout -b feature/ma-feature`
3. **Faire les modifications**
4. **Tester** : `npm run test`
5. **Commiter** : `git commit -m "feat: description"`
6. **Pousser** : `git push origin feature/ma-feature`
7. **Créer une Pull Request**

### Standards de code

- Utiliser **ESLint** : `npm run lint`
- Formater le code : `npm run format`
- TypeScript strict
- Tests pour chaque feature
- Documentation JSDoc

### Convention de commits

```
feat: nouvelle fonctionnalité
fix: correction de bug
docs: documentation
style: formatage
refactor: restructuration
test: tests
chore: maintenance
```

## 📄 Licence

Ce projet est sous licence **MIT**. Voir [LICENSE](LICENSE) pour les détails.

## 📚 Ressources

- [Documentation complète](docs/)
- [Architecture détaillée](docs/ARCHITECTURE.md)
- [Guide d'installation](docs/DEPLOYMENT.md)
- [API Reference](docs/API.md)
- [Guide de contribution](CONTRIBUTING.md)

## 🤝 Équipe

Créé avec ❤️ pour renforcer la souveraineté alimentaire en Afrique.

## 💬 Support

Pour toute question ou problème :
- Ouvrir une [Issue](https://github.com/jasonnzabara03-source/AGRI-ZOAX/issues)
- Rejoindre notre [Discussion](https://github.com/jasonnzabara03-source/AGRI-ZOAX/discussions)

---

**Ensemble, cultivons l'avenir ! 🌱**
