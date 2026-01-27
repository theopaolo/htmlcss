---
layout: ../layouts/MarkdownLayout.astro
title: Quiz — Valide tes connaissances
---

# Quiz — Valide tes connaissances

Réponds à ces questions **sans regarder les fiches**. Note tes réponses, puis vérifie à la fin.

---

## Quiz 1 — Fonctionnement du web

### Questions

**1.** Que signifie HTTP ?

- A) Home Transfer Text Protocol
- B) High Tech Transfer Program
- C) HyperText Transfer Protocol
- D) HyperText Technical Process

**2.** Qu'est-ce que le "client" dans le modèle client-serveur ?

- A) Le développeur qui crée le site
- B) La base de données
- C) Le câble réseau
- D) Le navigateur de l'utilisateur

**3.** Quel code HTTP indique qu'une page n'a pas été trouvée ?

- A) 200
- B) 301
- C) 500
- D) 404

**4.** Quelle partie de l'URL `https://www.example.com/blog/article.html` représente le chemin ?

- A) `https://`
- B) `/blog/article.html`
- C) `www.example.com`
- D) `.html`

**5.** Qu'est-ce que le DNS ?

- A) Un système qui traduit les noms de domaine en adresses IP
- B) Un langage de programmation
- C) Un type de serveur web
- D) Un protocole de sécurité

---

## Quiz 2 — Chemins et arborescence

### Questions

**1.** Quel est le problème avec ce nom de fichier : `Ma Photo été.jpg` ?

- A) Il est trop long
- B) L'extension est incorrecte
- C) Il contient des espaces et un accent
- D) Il manque un underscore

**2.** Que signifie `..` dans un chemin relatif ?

- A) Le dossier actuel
- B) Le dossier racine
- C) Un fichier caché
- D) Le dossier parent (remonter d'un niveau)

**3.** Dans l'arborescence suivante, tu es dans `/projet/pages/`. Quel chemin relatif permet d'accéder à `style.css` ?

```
projet/
├── css/
│   └── style.css
├── pages/
│   └── contact.html
└── index.html
```

- A) `css/style.css`
- B) `/css/style.css`
- C) `../css/style.css`
- D) `../../css/style.css`

**4.** Quelle convention de nommage est recommandée pour les fichiers HTML/CSS ?

- A) camelCase (`monFichier.html`)
- B) kebab-case (`mon-fichier.html`)
- C) PascalCase (`MonFichier.html`)
- D) SCREAMING_CASE (`MON_FICHIER.html`)

**5.** Pourquoi éviter les chemins absolus dans un projet web ?

- A) Ils sont plus longs à écrire
- B) Ils ralentissent le site
- C) Ils ne sont pas supportés par tous les navigateurs
- D) Ils ne fonctionnent que sur une machine spécifique

---

## Quiz 3 — HTML

### Questions

**1.** Combien de balises `<h1>` doit-on avoir par page ?

- A) Autant qu'on veut
- B) Au moins deux
- C) Une seule
- D) Aucune, c'est déprécié

**2.** Quel attribut est obligatoire sur une balise `<img>` ?

- A) `title`
- B) `src` et `alt`
- C) `src` uniquement
- D) `alt` uniquement

**3.** Quelle balise est utilisée pour le contenu principal d'une page ?

- A) `<content>`
- B) `<primary>`
- C) `<body>`
- D) `<main>`

**4.** Où place-t-on la balise `<title>` ?

- A) Dans `<body>`
- B) Dans `<header>`
- C) Dans `<head>`
- D) N'importe où

**5.** Quelle est la différence entre `<strong>` et `<b>` ?

- A) Aucune, ils font la même chose
- B) `<b>` est plus récent
- C) `<strong>` ne fonctionne qu'avec CSS
- D) `<strong>` a une valeur sémantique (importance), `<b>` est purement visuel

**6.** À quoi sert la balise `<meta name="viewport">` ?

- A) Définir la couleur du navigateur
- B) Améliorer le SEO
- C) Accélérer le chargement
- D) Adapter la page aux écrans mobiles

**7.** Quelle balise utiliser pour une liste de navigation ?

- A) `<nav>`
- B) `<list>`
- C) `<menu>`
- D) `<navigation>`

---

## Quiz 4 — CSS Fondamentaux

### Questions

**1.** Quel sélecteur cible tous les éléments avec `class="important"` ?

- A) `#important`
- B) `important`
- C) `*important`
- D) `.important`

**2.** Quelle est la bonne syntaxe pour lier un fichier CSS externe ?

- A) `<style src="style.css">`
- B) `<css file="style.css">`
- C) `<link rel="stylesheet" href="style.css">`
- D) `<import url="style.css">`

**3.** Quelle est la différence entre `padding` et `margin` ?

- A) `padding` est pour le texte, `margin` est pour les images
- B) Ils sont identiques
- C) `padding` est l'espace intérieur, `margin` est l'espace extérieur
- D) `margin` est déprécié en CSS3

**4.** Comment centrer horizontalement un élément block avec une largeur définie ?

- A) `text-align: center`
- B) `align: center`
- C) `center: true`
- D) `margin: 0 auto`

**5.** Quelle unité est relative à la taille de police du parent ?

- A) `px`
- B) `em`
- C) `%`
- D) `vw`

**6.** Que fait `box-sizing: border-box` ?

- A) Ajoute une bordure automatique
- B) Centre l'élément dans sa boîte
- C) Crée une ombre portée
- D) Inclut padding et border dans la largeur totale

---

## Quiz 5 — Variables CSS

### Questions

**1.** Comment déclare-t-on une variable CSS ?

- A) `$couleur: blue;`
- B) `--couleur: blue;`
- C) `@couleur: blue;`
- D) `var couleur = blue;`

**2.** Où doit-on généralement définir les variables pour qu'elles soient accessibles partout ?

- A) Dans `body`
- B) Dans `html`
- C) Dans `:root`
- D) Dans `*`

**3.** Comment utilise-t-on une variable CSS ?

- A) `color: $couleur;`
- B) `color: --couleur;`
- C) `color: get(couleur);`
- D) `color: var(--couleur);`

**4.** Les variables CSS peuvent stocker :

- A) Uniquement des couleurs
- B) Uniquement des nombres
- C) Uniquement des chaînes de caractères
- D) N'importe quelle valeur CSS valide

**5.** Que fait `var(--couleur, red)` ?

- A) Mélange `--couleur` et `red`
- B) Définit `--couleur` à `red`
- C) Utilise `--couleur`, ou `red` si la variable n'existe pas
- D) Erreur de syntaxe

---

## Quiz 6 — Flexbox

### Questions

**1.** Quelle propriété active Flexbox sur un conteneur ?

- A) `flex: 1`
- B) `flexbox: true`
- C) `display: flex`
- D) `layout: flex`

**2.** Comment faire passer les éléments flex à la ligne quand il n'y a plus de place ?

- A) `flex-break: true`
- B) `overflow: wrap`
- C) `flex-flow: break`
- D) `flex-wrap: wrap`

**3.** `justify-content` contrôle l'alignement sur quel axe (par défaut) ?

- A) Vertical
- B) Horizontal
- C) Les deux
- D) Diagonal

**4.** Que signifie `flex: 1` sur un élément enfant ?

- A) L'élément fait 1px de large
- B) L'élément est le premier de la liste
- C) L'élément prend tout l'espace disponible (réparti équitablement)
- D) L'élément a une priorité de 1

**5.** Quelle valeur de `justify-content` met un espace égal entre les éléments (mais pas aux extrémités) ?

- A) `space-around`
- B) `space-evenly`
- C) `center`
- D) `space-between`

---

## Quiz 7 — Responsive Design

### Questions

**1.** Que signifie "mobile-first" ?

- A) Créer d'abord une app mobile
- B) Tester uniquement sur mobile
- C) Écrire le CSS de base pour mobile, puis ajouter des styles pour les grands écrans
- D) Bloquer l'accès aux ordinateurs

**2.** Que fait `clamp(1rem, 5vw, 3rem)` ?

- A) Fixe la valeur à 5vw
- B) Retourne une valeur fluide entre 1rem minimum et 3rem maximum
- C) Choisit aléatoirement entre les trois valeurs
- D) Erreur de syntaxe

**3.** Quelle est la syntaxe correcte pour une media query ?

- A) `@media screen > 768px { }`
- B) `@screen (768px) { }`
- C) `@responsive 768px { }`
- D) `@media (min-width: 768px) { }`

**4.** Quelle taille minimale est recommandée pour les zones tactiles sur mobile ?

- A) 20x20 pixels
- B) 32x32 pixels
- C) 44x44 pixels
- D) 60x60 pixels

**5.** Quelle est la différence principale entre media queries et container queries ?

- A) Les media queries sont plus récentes
- B) Les container queries ne fonctionnent pas sur mobile
- C) Les media queries réagissent au viewport, les container queries au conteneur parent
- D) Aucune différence

**6.** Que fait `@media (prefers-color-scheme: dark)` ?

- A) Force le mode sombre
- B) Assombrit automatiquement les couleurs
- C) Désactive les couleurs
- D) Détecte si l'utilisateur préfère le mode sombre

---

## Quiz 8 — Git

### Questions

**1.** Quelle commande initialise un nouveau repository Git ?

- A) `git start`
- B) `git init`
- C) `git create`
- D) `git new`

**2.** Quelle commande permet de voir l'état des fichiers (modifiés, staged, etc.) ?

- A) `git log`
- B) `git show`
- C) `git status`
- D) `git check`

**3.** À quoi sert la "staging area" (zone de préparation) ?

- A) À stocker les fichiers supprimés
- B) À tester le code avant déploiement
- C) À sauvegarder automatiquement
- D) À choisir quels fichiers seront dans le prochain commit

**4.** Quel est un bon message de commit ?

- A) `update`
- B) `Ajoute la page de contact avec formulaire`
- C) `fix`
- D) `changes`

**5.** Quel fichier ne doit JAMAIS être commité dans un projet Node.js ?

- A) `package.json`
- B) `index.html`
- C) `node_modules/`
- D) `README.md`

**6.** Comment annuler un `git add` (retirer un fichier de la staging area) ?

- A) `git undo`
- B) `git remove fichier`
- C) `git unstage fichier`
- D) `git reset HEAD fichier`

**7.** Quelle commande envoie les commits vers GitHub ?

- A) `git push`
- B) `git upload`
- C) `git send`
- D) `git commit`

## Questions ouvertes (bonus)

Ces questions n'ont pas de réponse unique. Réfléchis et formule ta propre réponse :

1. **Pourquoi séparer le HTML et le CSS dans des fichiers différents ?**

2. **Quel est l'avantage d'utiliser des balises sémantiques plutôt que des `<div>` partout ?**

3. **Pourquoi l'approche mobile-first est-elle recommandée ?**

4. **Dans quels cas utiliserais-tu une container query plutôt qu'une media query ?**

5. **Pourquoi est-il important d'écrire de bons messages de commit ?**
