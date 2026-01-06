---
layout: ../layouts/MarkdownLayout.astro
title: Chemins et arborescence de fichiers
---

# Chemins et arborescence de fichiers

Dans cette fiche, nous allons parler des **chemins** (_paths_ en anglais), du **terminal** ou **ligne de commande** (CLI - Command Line Interface). Il est important de comprendre comment s'organisent les fichiers dans un serveur, c'est-à-dire un ordinateur comme celui sur lequel vous travaillez.

L'**arborescence** et les **chemins** sont des notions importantes à clarifier. Ils permettent de comprendre où se trouvent nos fichiers dans une machine ou dans un projet — ce sont les bases de l'architecture d'un projet.

## Nommage des fichiers

Le **nommage des fichiers** est très important. En règle générale, on va favoriser des noms :

- **Sans accents** et **sans caractères spéciaux** (é, à, !, ?, etc.)
- **En minuscules**
- **Sans espaces**

Autrement, selon la machine ou le serveur, ces fichiers peuvent ne pas être retrouvés correctement.

### Conventions de nommage

Il existe plusieurs modes de rédaction utilisés en programmation :

| Convention     | Exemple            | Usage                      |
| -------------- | ------------------ | -------------------------- |
| **kebab-case** | `mon-fichier.html` | Noms de fichiers, URLs     |
| **snake_case** | `mon_fichier.py`   | Fichiers Python, variables |
| **camelCase**  | `monFichier.js`    | Variables JavaScript       |
| **PascalCase** | `MonComposant.jsx` | Composants React, classes  |

Pour vos fichiers HTML/CSS, utilisez le **kebab-case** : `style.css`, `index.html`, `mon-projet.html`

### Pourquoi ces conventions ?

Ces règles existent pour des raisons techniques :

- **Pas d'espaces** : les espaces dans les URLs doivent être encodés (`%20`), ce qui complique les chemins
- **Pas d'accents** : certains serveurs web ne gèrent pas correctement les caractères spéciaux
- **Minuscules** : Linux distingue `Image.jpg` de `image.jpg` (pas Windows ni Mac) — ça crée des bugs invisibles

## Qu'est-ce qu'un chemin ?

Un **chemin** (_path_) est l'emplacement unique d'un fichier ou d'un dossier. Il peut être **absolu** ou **relatif**.

### Chemin absolu

Un chemin **absolu** indique l'adresse complète d'un fichier depuis la racine du système.

**Caractéristiques :**

- Commence toujours par `/` (Mac/Linux) ou `C:\` (Windows)
- Fonctionne quel que soit votre position actuelle
- Toujours accessible de la même manière

**Exemples :**

```
/Users/marcel/coursdeweb/final/presentation.ppt   (Mac/Linux)
C:\Users\marcel\coursdeweb\final\presentation.ppt (Windows)
```

**Sur le web :**

```
https://www.monsupersite.com/monfichier.html
```

Les URLs sont des chemins absolus !

### Chemin relatif

Un chemin **relatif** indique l'emplacement d'un fichier par rapport à votre position actuelle.

**Caractéristiques :**

- Ne commence PAS par `/`
- Dépend de votre position actuelle
- Plus flexible pour les projets web

**Symboles spéciaux :**

- `.` → Le dossier actuel
- `..` → Le dossier parent (remonter d'un niveau)

### Pourquoi préférer les chemins relatifs ?

Un projet avec des chemins relatifs est **portable** : tu peux le déplacer, le partager, le mettre sur un serveur — les liens fonctionneront toujours.

Avec des chemins absolus comme `/Users/marcel/mon-projet/style.css`, le projet ne marchera que sur l'ordinateur de Marcel.

### Exemples pratiques

Imaginons cette arborescence :

```
/Users/marcel/
├── coursdeweb/
│   ├── final/
│   │   └── presentation.ppt
│   └── brouillon/
│       └── notes.txt
└── choses/
    └── pictures/
        └── chat.jpg
```

**Situation 1 :** Vous êtes dans `/Users/marcel/`

Pour accéder à `presentation.ppt` :

```
coursdeweb/final/presentation.ppt
```

ou

```
./coursdeweb/final/presentation.ppt
```

**Situation 2 :** Vous êtes dans `/Users/marcel/choses/`

Pour accéder à `presentation.ppt`, vous devez d'abord remonter au dossier parent :

```
../coursdeweb/final/presentation.ppt
```

**Situation 3 :** Vous êtes dans `/Users/marcel/choses/pictures/`

Pour accéder à `presentation.ppt`, vous devez remonter deux fois :

```
../../coursdeweb/final/presentation.ppt
```

### Exemple d'arborescence de projet

```
mon-projet/
├── index.html
├── css/
│   ├── style.css
│   └── reset.css
├── js/
│   └── app.js
├── images/
│   ├── logo.png
│   └── background.jpg
└── pages/
    └── contact.html
```

**Dans `index.html`, pour lier le CSS :**

```html
<link rel="stylesheet" href="css/style.css" />
```

**Dans `pages/contact.html`, pour lier le CSS :**

```html
<link rel="stylesheet" href="../css/style.css" />
```

(On remonte d'un niveau avec `..` pour sortir du dossier `pages/`)

**Dans `index.html`, pour afficher une image :**

```html
<img src="images/logo.png" alt="Logo" />
```

---

### Récapitulatif

- Utilise des **chemins relatifs** dans tes projets web
- Respecte la **casse** (majuscules/minuscules) — Linux y est sensible
- Utilise toujours `/` (pas `\`) même sur Windows/`et`\` (utilisez toujours `/` pour le web)

---

## Exercice pratique

Créez cette arborescence sur votre ordinateur :

```
exercice-chemins/
├── index.html
├── styles/
│   └── main.css
└── assets/
    ├── images/
    │   └── photo.jpg
    └── fonts/
        └── police.woff2
```

**Question :** Dans `index.html`, quel chemin relatif utiliser pour :

1. Lier le fichier `main.css` ?
2. Afficher l'image `photo.jpg` ?
3. Charger la police `police.woff2` dans le CSS ?

**Réponses :**

1. `<link rel="stylesheet" href="styles/main.css">`
2. `<img src="assets/images/photo.jpg" alt="Photo">`
3. Dans `main.css` : `url('../assets/fonts/police.woff2')`
