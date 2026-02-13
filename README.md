# Express Resto - Application de Commande Restaurant

Application web pour restaurant avec système de commande par table via WhatsApp.

## 📁 Structure des fichiers

- `index.html` - Page principale du menu (affichée aux clients)
- `admin-resto.html` - Interface d'administration pour le gérant
- `admin-dev.html` - Interface développeur pour la configuration
- `qr-generator.html` - Générateur de QR codes pour les tables
- `vercel.json` - Configuration Vercel (redirections et headers)

## 🚀 Déploiement sur Vercel

### Méthode 1 : Déploiement via interface web
1. Connectez-vous sur [Vercel](https://vercel.com)
2. Cliquez sur "Add New" → "Project"
3. Importez votre dépôt Git (GitHub, GitLab, Bitbucket)
4. Vercel détectera automatiquement la configuration et déploiera

### Méthode 2 : Déploiement via Git
1. Créez un dépôt Git :
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   ```
2. Poussez vers GitHub/GitLab/Bitbucket
3. Connectez le dépôt à Vercel depuis le dashboard

### Méthode 3 : Déploiement via CLI Vercel
1. Installez Vercel CLI : `npm i -g vercel`
2. Dans le dossier du projet : `vercel`
3. Suivez les instructions

## ⚙️ Configuration

### URLs de redirection
Le fichier `vercel.json` configure automatiquement les redirections :
- `/table/1` → `/?table=1`
- `/t/1` → `/?table=1`

### Accès aux pages
- **Menu client** : `https://votre-site.vercel.app/?table=1`
- **Admin gérant** : `https://votre-site.vercel.app/admin-resto.html`
- **Admin dev** : `https://votre-site.vercel.app/admin-dev.html`
- **Générateur QR** : `https://votre-site.vercel.app/qr-generator.html`

## 📱 Fonctionnalités

- ✅ Menu interactif avec images
- ✅ Panier de commande
- ✅ Envoi automatique vers WhatsApp
- ✅ Gestion des disponibilités produits
- ✅ Interface d'administration
- ✅ QR codes pour chaque table
- ✅ Statut ouvert/fermé du restaurant

## 🔧 Modifications après déploiement

1. Accédez à `/admin-dev.html` avec le mot de passe : `dev2024`
2. Configurez le numéro WhatsApp du gérant
3. L'admin gérant peut ensuite gérer le menu via `/admin-resto.html` (mot de passe : `resto2024`)

## 📞 Support

Pour toute question, contactez le développeur.
