# Vivibot - Prédicteur de Cartes Baccarat

Bot Telegram spécialisé dans l'analyse et la prédiction automatique des jeux Baccarat.

## Fonctionnalités Principales

### 🔮 Système de Prédiction Automatique
- Détecte 3 costumes différents (♠️♥️♦️♣️) dans n'importe quelle parenthèse
- Génère automatiquement une prédiction pour le numéro suivant (+1)
- Format: `🔵[N+1] 🔵3K: statut :⏳`

### 🔍 Système de Vérification
- Vérifie les prédictions existantes sur messages édités
- Analyse SEULEMENT le premier parenthèse pour validation
- Statuts: ✅0️⃣/✅1️⃣/✅2️⃣/✅3️⃣ ou ❌⭕

### 📊 Gestion des Messages
- Messages temporaires (⏰▶️🕐➡️): Stockés et ignorés
- Messages finaux (✅🔰): Traités pour prédiction/vérification
- Double protection contre les doublons

## Configuration Déploiement

### Variables d'environnement requises:
```
BOT_TOKEN=votre_token_telegram
WEBHOOK_URL=https://votre-app.onrender.com (optionnel)
PORT=10000
```

### Canal surveillé:
- **Baccarat Kouamé** (-1002682552255)
- **Groupe de statistiques** (-1002646551216)

## Instructions de Déploiement

1. **Render.com:**
   - Uploadez ce package complet
   - Configurez les variables d'environnement
   - Le bot démarre automatiquement avec webhook

2. **Fonctionnement:**
   - Surveille le canal en temps réel
   - Analyse automatique des messages
   - Prédictions et vérifications automatiques

## Architecture Technique

- **Flask**: Serveur web pour webhooks
- **Mode dual**: Webhook (production) + Polling (développement)
- **Système anti-doublon**: Hash des messages traités
- **Logs détaillés**: 🔮 PRÉDICTION vs 🔍 VÉRIFICATION

## Exemple d'Utilisation

```
Message reçu: #N123. ✅6(K♠️Q♥️A♦️) - 5(J♣️4♣️)
↓
Bot détecte: 3 costumes différents dans première parenthèse
↓
Génère: 🔵124 🔵3K: statut :⏳
↓
Attend vérification sur message N124 édité
```

Développé par l'équipe Vivibot - Juillet 2025