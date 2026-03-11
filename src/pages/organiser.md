---
layout: ../layouts/MarkdownLayout.astro
title: Organiser un projet web
---

# Organiser un projet web

## Pourquoi l'organisation est importante ?

Une grosse partie du travail de développement web consiste à **être organisé** et savoir où ranger les choses correctement.

❌ **À éviter :** Mettre tous les fichiers à la racine (au niveau zéro du projet)
✅ **À faire :** Structurer les fichiers dans des dossiers logiques

Une bonne organisation permet de :

- Retrouver rapidement les fichiers
- Faciliter la collaboration
- Maintenir le projet sur le long terme
- Déployer facilement

---

## Structure de base d'un projet web

Un projet web est généralement un **dossier** avec un nom, par exemple : `/mon-projet-web/`

Dans ce dossier, on range :

- Le code (HTML, CSS, JavaScript)
- Les ressources (images, vidéos, polices, etc.)

### Arborescence recommandée

```
mon-projet-web/
├── index.html          ← Point d'entrée (OBLIGATOIRE)
├── css/
│   ├── style.css       ← Styles principaux
│   └── reset.css       ← Reset CSS (optionnel)
├── js/
│   ├── app.js          ← Script principal
│   └── lib.js          ← Bibliothèques/utilitaires
├── assets/
│   ├── images/
│   │   ├── logo.png
│   │   ├── hero.jpg
│   │   └── icons/
│   │       ├── home.svg
│   │       └── menu.svg
│   ├── fonts/
│   │   ├── Roboto-Regular.woff2
│   │   └── Montserrat-Bold.woff2
│   └── videos/
│       └── demo.mp4
├── pages/              ← Pages secondaires (optionnel)
│   ├── about.html
│   └── contact.html
└── README.md           ← Documentation du projet
```

---

## Explication de la structure

### Fichiers à la racine

**`index.html`** : **OBLIGATOIRE**

- C'est le **point d'entrée** de votre site
- Les serveurs web cherchent toujours un fichier `index.html` en premier
- Exemple : `https://monsite.com/` affiche automatiquement `index.html`

**`README.md`** : Fortement recommandé

- Documente votre projet
- Explique comment l'installer et l'utiliser

### Dossier `/css/`

Contient tous les fichiers CSS :

- `style.css` → Vos styles principaux
- `reset.css` ou `normalize.css` → Pour uniformiser le rendu entre navigateurs
- `variables.css` → Variables CSS (couleurs, espacements, etc.)

### Dossier `/js/`

Contient tous les fichiers JavaScript :

- `app.js` ou `main.js` → Script principal
- `utils.js` ou `lib.js` → Fonctions utilitaires
- `components/` → Composants réutilisables (si nécessaire)

### Dossier `/assets/`

Regroupe **toutes les ressources** (images, polices, vidéos, etc.)

**Pourquoi `/assets/` ?**

- Sépare clairement le code des ressources
- Facilite la gestion et le déploiement
- Structure universellement reconnue

**Sous-dossiers :**

- `/images/` → Photos, illustrations, icônes
- `/fonts/` → Polices personnalisées (`.woff2`, `.woff`)
- `/videos/` → Fichiers vidéo
- `/audio/` → Fichiers audio (si nécessaire)

### Dossier `/pages/` (optionnel)

Si votre site a plusieurs pages HTML, créez un dossier `/pages/` :

```
pages/
├── about.html
├── services.html
└── contact.html
```

**Note :** `index.html` reste à la racine !

---

## Exemple complet avec chemins

Voici comment lier les fichiers entre eux :

**Structure :**

```
mon-site/
├── index.html
├── css/
│   └── style.css
├── js/
│   └── app.js
└── assets/
    └── images/
        └── logo.png
```

**Dans `index.html` :**

```html
<!DOCTYPE html>
<html lang="fr">
  <head>
    <meta charset="UTF-8" />
    <title>Mon Site</title>
    <!-- Lien vers le CSS -->
    <link rel="stylesheet" href="css/style.css" />
  </head>
  <body>
    <header>
      <!-- Lien vers l'image -->
      <img src="assets/images/logo.png" alt="Logo" />
    </header>

    <!-- Lien vers le JavaScript -->
    <script src="js/app.js"></script>
  </body>
</html>
```

---

## Conventions de nommage

### Fichiers et dossiers

✅ **Bonnes pratiques :**

- `index.html` ✓
- `style.css` ✓
- `mon-projet.html` ✓
- `background-image.jpg` ✓

❌ **À éviter :**

- `Index.HTML` ✗ (majuscules)
- `mon site.html` ✗ (espaces)
- `Style_Final_v2_FINAL.css` ✗ (noms confus)
- `photo été.jpg` ✗ (accent + espace)

### Règles

1. **Minuscules uniquement** : `style.css`, pas `Style.css`
2. **Kebab-case** : `mon-fichier.html`, pas `mon_fichier.html`
3. **Pas d'espaces** : `logo.png`, pas `logo du site.png`
4. **Pas d'accents** : `image.jpg`, pas `été.jpg`
5. **Descriptif** : `hero-banner.jpg`, pas `img123.jpg`

---

## À toi de jouer !

### Exercice 1 : Créer une structure

Crée cette arborescence sur ton ordinateur :

```
mon-premier-site/
├── index.html
├── css/
│   └── style.css
├── js/
│   └── app.js
└── assets/
    └── images/
        ├── logo.png
        └── background.jpg
```

**Commandes CLI (terminal) :**

```bash
mkdir mon-premier-site
cd mon-premier-site
touch index.html
mkdir -p css js assets/images
touch css/style.css js/app.js
```

### Exercice 2 : Écrire les chemins

Une fois la structure créée, réponds à ces questions :

1. Quel chemin utiliser dans `index.html` pour lier `style.css` ?
2. Quel chemin utiliser dans `index.html` pour afficher `logo.png` ?
3. Quel chemin utiliser dans `style.css` pour définir `background.jpg` comme fond ?

**Réponses :**

1. `<link rel="stylesheet" href="css/style.css">`
2. `<img src="assets/images/logo.png" alt="Logo">`
3. `background-image: url('../assets/images/background.jpg');`

---

## Conseils bonus

Documente ton projet dans un fichier `README.md` à la racine :

```markdown
# Mon Projet Web

## Description

Site portfolio personnel.

## Structure

- `/css/` : Feuilles de style
- `/js/` : Scripts JavaScript
- `/assets/` : Images et ressources

## Pour commencer

Ouvre `index.html` dans un navigateur.
```

Un bon README aide les autres (et ton futur toi) à comprendre le projet rapidement.

### Et ensuite ?

Maintenant que tu sais organiser un projet, tu vas apprendre à :

- **Sauvegarder ton travail** avec Git (contrôle de version)
- **Partager ton code** sur GitHub
- **Collaborer** avec d'autres développeurs

Voir la fiche [Git - Contrôle de version](/git/)
