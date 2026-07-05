# 🚀 Guide de déploiement GitHub

## Étape 1 : Créer un repository GitHub

1. Allez sur [github.com/new](https://github.com/new)
2. Nom du repo : `nourai-website` (ou le nom que vous voulez)
3. Visibilité : **Public** (pour GitHub Pages gratuit)
4. Cochez "Add a README file" (optionnel)
5. Cliquez **Create repository**

## Étape 2 : Uploader les fichiers

### Option A — Interface web (simple)
1. Sur votre repo GitHub, cliquez sur **"Add file" → "Upload files"**
2. Glissez-déposez TOUS les fichiers du dossier `nourai-site/`
3. Commit message : `Initial commit`
4. Cliquez **Commit changes**

### Option B — Ligne de commande (recommandé)

```bash
# Se placer dans le dossier nourai-site
cd nourai-site

# Initialiser Git
git init

# Ajouter le remote (remplacez USERNAME par votre nom GitHub)
git remote add origin https://github.com/USERNAME/nourai-website.git

# Ajouter tous les fichiers
git add .

# Commit
git commit -m "Initial commit : NourAI website"

# Push
git push -u origin main
```

## Étape 3 : Activer GitHub Pages

1. Sur votre repo, allez dans **Settings** (onglet en haut)
2. Dans le menu de gauche, cliquez sur **Pages**
3. Source : **Deploy from a branch**
4. Branch : **main** / **root**
5. Cliquez **Save**

## Étape 4 : Attendre le déploiement

- GitHub Pages met **1-2 minutes** à déployer
- Votre site sera accessible à :
  `https://USERNAME.github.io/nourai-website/`

## ⚠️ Important : Chemins relatifs

Vérifiez que vos liens utilisent des chemins **relatifs** :

```html
<!-- ✅ Correct -->
<a href="pages/demo.html">Démo</a>
<link rel="stylesheet" href="style.css">

<!-- ❌ Incorrect (absolu) -->
<a href="/pages/demo.html">Démo</a>
```

## 🔧 Configuration pour Cloudflare Pages

Si vous préférez Cloudflare Pages (plus rapide, CDN global) :

1. Allez sur [dash.cloudflare.com](https://dash.cloudflare.com)
2. **Pages** → **Create a project**
3. Connectez votre compte GitHub
4. Sélectionnez le repo `nourai-website`
5. Framework preset : **None**
6. Build command : *(laissez vide)*
7. Build output directory : *(laissez vide)*
8. Cliquez **Save and Deploy**

## 🔄 Mise à jour du site

Pour modifier le site plus tard :

```bash
cd nourai-site
# Modifiez vos fichiers...
git add .
git commit -m "Mise à jour du design"
git push
```

Le site se mettra à jour automatiquement en 1-2 minutes.

## 📞 Support

En cas de problème :
- Vérifiez la console du navigateur (F12 → Console)
- Assurez-vous que les fichiers CSS/JS sont bien chargés (onglet Network)
- Vérifiez les chemins relatifs dans le code source
