
# 🚢 GLAS Shipping - Marketplace Global de Bateaux

Une plateforme marketplace moderneetprofessionnelle pour la vente de bateaux, navires et yachts à l'échelle mondiale.

## 📋 Caractéristiques

- ✅ **Catalogue complet** de bateaux, navires et yachts
- ✅ **Recherche et filtrage avancés** (type, prix, année, etc.)
- ✅ **Profils vendeurs/acheteurs** avec système de notation
- ✅ **Système de messagerie en temps réel** (WebSocket)
- ✅ **Paiements mondiaux** (Stripe + PayPal, 135+ devises)
- ✅ **Système d'authentification** sécurisé (JWT)
- ✅ **Notifications en temps réel**
- ✅ **Upload d'images** et gestion de documents
- ✅ **Interface responsive** et moderne

## 🛠️ Stack Technique

### Frontend
- **Next.js 14** - React framework moderne
- **TypeScript** - Typage statique
- **Tailwind CSS** - Styling
- **Zustand** - State management
- **React Query** - Data fetching
- **Stripe.js** - Paiements Stripe
- **Socket.io Client** - Messagerie temps réel

### Backend
- **Node.js + Express** - API REST
- **TypeScript** - Typage statique
- **PostgreSQL** - Base de données
- **Sequelize** - ORM
- **JWT** - Authentification
- **Stripe API** - Paiements Stripe
- **PayPal API** - Paiements PayPal
- **Socket.io** - WebSocket pour messagerie
- **Redis** - Caching

## 📁 Structure du Projet

```
glass-shipping/
├── frontend/                 # Application Next.js
│   ├── src/
│   │   ├── pages/           # Pages Next.js
│   │   ├── components/      # Composants React
│   │   ├── utils/           # Utilitaires
│   │   ├── types/           # Types TypeScript
│   │   └── styles/          # Styles globaux
│   ├── package.json
│   ├── next.config.js
│   ├── tsconfig.json
│   └── tailwind.config.ts
│
├── backend/                  # API Express
│   ├── src/
│   │   ├── server.ts        # Serveur principal
│   │   ├── config/          # Configuration
│   │   ├── models/          # Modèles Sequelize
│   │   ├── routes/          # Routes API
│   │   ├── controllers/     # Contrôleurs
│   │   ├── services/        # Services métier
│   │   ├── middleware/      # Middlewares
│   │   └── utils/           # Utilitaires
│   ├── package.json
│   ├── tsconfig.json
│   └── .env.example
│
└── package.json             # Dépendances root
```

## 🚀 Installation et Démarrage

### Prérequis
- Node.js 18+
- PostgreSQL 13+
- npm ou yarn

### 1. Cloner le repository
```bash
git clone https://github.com/peaacemaker/glass-shipping.git
cd glass-shipping
```

### 2. Configuration de l'environnement
```bash
cp .env.example .env
# Éditer .env avec vos paramètres
```

### 3. Installation des dépendances

```bash
# Installation globale
npm install

# Ou installez séparément
cd frontend && npm install
cd ../backend && npm install
```

### 4. Configuration de la base de données
```bash
cd backend
# Créer les tables
npm run migrate

# Optionnel: Remplir avec des données de test
npm run seed
```

### 5. Démarrage du serveur de développement
```bash
npm run dev
```

Cela lancera simultanément:
- **Frontend**: http://localhost:3000
- **Backend**: http://localhost:3001

## 📦 Variables d'Environnement

Voir `.env.example` pour la liste complète. Les variables clés:

```env
# Base de données
DATABASE_URL=postgresql://user:pass@localhost:5432/glass_shipping

# JWT
JWT_SECRET=your_secret_key

# Stripe
NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY=pk_test_...
STRIPE_SECRET_KEY=sk_test_...

# PayPal
PAYPAL_CLIENT_ID=...
PAYPAL_SECRET=...

# URLs
NEXT_PUBLIC_API_URL=http://localhost:3001
NEXT_PUBLIC_FRONTEND_URL=http://localhost:3000
```

## 🔐 Authentification

### Inscription (POST /api/auth/register)
```bash
curl -X POST http://localhost:3001/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "email": "user@example.com",
    "password": "password123",
    "firstName": "John",
    "lastName": "Doe",
    "role": "seller"
  }'
```

### Connexion (POST /api/auth/login)
```bash
curl -X POST http://localhost:3001/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "user@example.com",
    "password": "password123"
  }'
```

Réponse:
```json
{
  "success": true,
  "data": {
    "user": {...},
    "token": "eyJhbGciOiJIUzI1NiIs..."
  }
}
```

## 💳 Intégration des Paiements

### Stripe
Les paiements Stripe sont intégrés pour 135+ devises. Utilisez la clé publique pour le frontend.

### PayPal
PayPal est disponible comme alternative pour les clients préférant cette méthode.

## 📡 API Endpoints

### Authentification
- `POST /api/auth/register` - Inscription
- `POST /api/auth/login` - Connexion

### Bateaux/Navires
- `GET /api/vessels` - Lister tous les bateaux
- `GET /api/vessels/:id` - Détails d'un bateau
- `POST /api/vessels` - Créer une annonce (authentifié)
- `PUT /api/vessels/:id` - Modifier une annonce
- `DELETE /api/vessels/:id` - Supprimer une annonce

### Utilisateurs
- `GET /api/users/:id` - Profil utilisateur
- `PUT /api/users/profile` - Modifier le profil
- `GET /api/users/:id/vessels` - Annonces de l'utilisateur
- `POST /api/users/:id/review` - Laisser un avis

### Messagerie
- `GET /api/messages/conversations` - Conversations
- `GET /api/messages/conversations/:id` - Messages d'une conversation
- `POST /api/messages/send` - Envoyer un message
- `PUT /api/messages/:id/read` - Marquer comme lu

### Transactions
- `POST /api/transactions/stripe/create-intent` - Créer intention de paiement Stripe
- `POST /api/transactions/stripe/confirm` - Confirmer paiement Stripe
- `POST /api/transactions/paypal/create-order` - Créer commande PayPal
- `POST /api/transactions/paypal/capture-order` - Capturer commande PayPal
- `GET /api/transactions/history` - Historique transactions

### Notifications
- `GET /api/notifications` - Lister les notifications
- `PUT /api/notifications/:id/read` - Marquer comme lue
- `PUT /api/notifications/read-all` - Marquer toutes comme lues

## 🧪 Tests

```bash
# Tests frontend
cd frontend && npm test

# Tests backend
cd backend && npm test
```

## 🌐 Déploiement

### Frontend (Vercel)
```bash
# Déployer sur Vercel
vercel
```

### Backend (Heroku/Railway)
```bash
# Déployer sur Heroku
heroku create glass-shipping-api
heroku config:set DATABASE_URL=...
git push heroku main
```

## 📚 Documentation

Pour plus de détails, consultez:
- [Documentation Frontend](/frontend/README.md)
- [Documentation Backend](/backend/README.md)
- [Guide des paiements](/docs/PAYMENTS.md)

## 🤝 Contribution

Les contributions sont bienvenues! Consultez [CONTRIBUTING.md](CONTRIBUTING.md)

## 📄 Licence

MIT - Voir [LICENSE](LICENSE)

## 📞 Support

Pour toute question ou problème, ouvrez une issue sur GitHub.

---

**Développé avec ❤️ pour la communauté maritime mondiale**
