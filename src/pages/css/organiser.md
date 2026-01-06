---
layout: ../../layouts/MarkdownLayout.astro
title: Organiser son CSS en plusieurs fichiers
---

# Organiser son CSS en plusieurs fichiers

## Pourquoi découper son CSS ?

Quand ton projet grandit, un seul fichier `style.css` de 500+ lignes devient difficile à maintenir :

- Tu perds du temps à chercher où modifier quelque chose
- Tu risques de créer des conflits entre styles
- La collaboration devient compliquée

**Solution :** découper le CSS en plusieurs fichiers, chacun avec une responsabilité claire.

---

## Quand découper ?

| Situation                               | Conseil                            |
| --------------------------------------- | ---------------------------------- |
| Projet d'apprentissage, 1 page          | Un seul fichier `style.css` suffit |
| Site simple, 2-3 pages, < 300 lignes    | Un seul fichier suffit encore      |
| Site avec plusieurs pages, > 300 lignes | Commence à découper                |
| Projet professionnel                    | Découpage systématique             |

**Règle simple :** si tu scrolles pendant 10 secondes pour trouver un style, il est temps de découper.

---

## Structure de base

```
mon-projet/
├── index.html
├── css/
│   ├── reset.css         ← Réinitialise les styles par défaut
│   ├── variables.css     ← Variables CSS (couleurs, espacements)
│   ├── base.css          ← Styles de base (body, titres, liens)
│   ├── layout.css        ← Structure de page (header, main, footer)
│   ├── components.css    ← Composants réutilisables (cartes, boutons)
│   └── style.css         ← Fichier principal qui importe les autres
```

---

## Les différents fichiers

### 1. reset.css — Réinitialiser les styles

Chaque navigateur applique des styles par défaut différents. Un "reset" uniformise le point de départ.

**Version minimale :**

```css
/* reset.css */
*,
*::before,
*::after {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

img {
  max-width: 100%;
  display: block;
}

button,
input,
textarea,
select {
  font: inherit;
}
```

**Alternative :** utilise [Normalize.css](https://necolas.github.io/normalize.css/) qui corrige les différences entre navigateurs sans tout réinitialiser.

### 2. variables.css — Les valeurs réutilisables

Regroupe toutes tes variables CSS :

```css
/* variables.css */
:root {
  /* Couleurs */
  --primaire: #0066cc;
  --secondaire: #ff6600;
  --texte: #333;
  --fond: #fff;
  --fond-alt: #f5f5f5;

  /* Typographie */
  --police: system-ui, sans-serif;
  --taille-base: 1rem;

  /* Espacements */
  --espace-sm: 0.5rem;
  --espace-md: 1rem;
  --espace-lg: 2rem;

  /* Divers */
  --rayon: 8px;
  --ombre: 0 2px 8px rgba(0, 0, 0, 0.1);
}
```

### 3. base.css — Les fondations

Styles appliqués aux éléments HTML de base, sans classes :

```css
/* base.css */
html {
  font-size: 100%;
  scroll-behavior: smooth;
}

body {
  font-family: var(--police);
  font-size: var(--taille-base);
  line-height: 1.6;
  color: var(--texte);
  background-color: var(--fond);
}

h1,
h2,
h3,
h4,
h5,
h6 {
  line-height: 1.2;
  margin-bottom: var(--espace-sm);
}

h1 {
  font-size: 2.5rem;
}
h2 {
  font-size: 2rem;
}
h3 {
  font-size: 1.5rem;
}

p {
  margin-bottom: var(--espace-md);
}

a {
  color: var(--primaire);
  text-decoration: none;
}

a:hover {
  text-decoration: underline;
}

ul,
ol {
  margin-bottom: var(--espace-md);
  padding-left: var(--espace-lg);
}
```

### 4. layout.css — La structure de page

Styles pour les grandes zones de la page :

```css
/* layout.css */
.container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 var(--espace-md);
}

header {
  padding: var(--espace-md) 0;
  background: var(--fond);
  border-bottom: 1px solid var(--fond-alt);
}

nav {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

main {
  padding: var(--espace-lg) 0;
}

footer {
  padding: var(--espace-md) 0;
  background: var(--fond-alt);
  text-align: center;
}

/* Grilles */
.grille {
  display: flex;
  flex-wrap: wrap;
  gap: var(--espace-md);
}

.grille > * {
  flex: 1 1 300px;
}
```

### 5. components.css — Les composants réutilisables

Styles pour des éléments qui apparaissent à plusieurs endroits :

```css
/* components.css */

/* Boutons */
.bouton {
  display: inline-block;
  padding: var(--espace-sm) var(--espace-md);
  background: var(--primaire);
  color: white;
  border: none;
  border-radius: var(--rayon);
  cursor: pointer;
  text-decoration: none;
}

.bouton:hover {
  filter: brightness(0.9);
  text-decoration: none;
}

.bouton--secondaire {
  background: var(--secondaire);
}

/* Cartes */
.carte {
  background: var(--fond);
  border-radius: var(--rayon);
  box-shadow: var(--ombre);
  padding: var(--espace-md);
}

.carte__titre {
  margin-bottom: var(--espace-sm);
}

/* Badges */
.badge {
  display: inline-block;
  padding: 0.25em 0.5em;
  font-size: 0.875rem;
  background: var(--fond-alt);
  border-radius: 4px;
}
```

---

## Méthode 1 : Liens multiples dans le HTML

La méthode la plus simple — ajoute chaque fichier CSS dans le `<head>` :

```html
<head>
  <link rel="stylesheet" href="css/reset.css" />
  <link rel="stylesheet" href="css/variables.css" />
  <link rel="stylesheet" href="css/base.css" />
  <link rel="stylesheet" href="css/layout.css" />
  <link rel="stylesheet" href="css/components.css" />
</head>
```

**Avantage :** Simple à comprendre
**Inconvénient :** Plusieurs requêtes HTTP (un peu plus lent)

### Ordre des fichiers

L'ordre est important ! Le CSS s'applique en cascade :

1. `reset.css` — En premier, réinitialise tout
2. `variables.css` — Définit les variables utilisées partout
3. `base.css` — Styles des éléments de base
4. `layout.css` — Structure de page
5. `components.css` — Composants (peuvent surcharger le reste)

---

## Méthode 2 : Import dans un fichier principal

Utilise `@import` pour tout regrouper dans un fichier `style.css` :

```css
/* style.css */
@import url("reset.css");
@import url("variables.css");
@import url("base.css");
@import url("layout.css");
@import url("components.css");

/* Styles spécifiques à cette page (optionnel) */
```

Dans le HTML, un seul lien :

```html
<head>
  <link rel="stylesheet" href="css/style.css" />
</head>
```

**Avantage :** HTML plus propre
**Inconvénient :** `@import` peut être un peu plus lent (chargement séquentiel)

---

## Structure pour un projet plus gros

```
css/
├── style.css              ← Point d'entrée (importe le reste)
├── base/
│   ├── reset.css
│   ├── variables.css
│   └── typography.css
├── layout/
│   ├── header.css
│   ├── footer.css
│   └── grid.css
├── components/
│   ├── buttons.css
│   ├── cards.css
│   ├── forms.css
│   └── navigation.css
└── pages/
    ├── home.css
    ├── about.css
    └── contact.css
```

Le fichier principal importe tout :

```css
/* style.css */

/* Base */
@import url("base/reset.css");
@import url("base/variables.css");
@import url("base/typography.css");

/* Layout */
@import url("layout/header.css");
@import url("layout/footer.css");
@import url("layout/grid.css");

/* Components */
@import url("components/buttons.css");
@import url("components/cards.css");
@import url("components/forms.css");
@import url("components/navigation.css");

/* Pages */
@import url("pages/home.css");
```

---

## Bonnes pratiques

### Nommer clairement

| ✅ Bon           | ❌ À éviter |
| ---------------- | ----------- |
| `buttons.css`    | `btn.css`   |
| `navigation.css` | `nav.css`   |
| `variables.css`  | `vars.css`  |
| `components.css` | `comp.css`  |

Économiser 3 caractères ne vaut pas la perte de lisibilité.

### Un fichier = une responsabilité

Chaque fichier doit avoir un rôle clair. Si tu hésites sur où mettre un style, c'est peut-être que ta structure doit évoluer.

### Commenter les sections

Dans les fichiers longs, ajoute des commentaires :

```css
/* ========================================
   BOUTONS
   ======================================== */

.bouton { ... }
.bouton--primaire { ... }
.bouton--secondaire { ... }

/* ========================================
   CARTES
   ======================================== */

.carte { ... }
```

### Ne pas sur-découper

5-7 fichiers suffisent pour la plupart des projets. Créer 30 fichiers de 20 lignes chacun n'aide personne.

---

## Exercice pratique

1. Prends un projet existant avec un seul `style.css`
2. Crée cette structure :
   ```
   css/
   ├── reset.css
   ├── variables.css
   ├── base.css
   ├── layout.css
   ├── components.css
   └── style.css
   ```
3. Découpe ton CSS existant dans les bons fichiers
4. Configure les imports dans `style.css`
5. Teste que tout fonctionne toujours

**Critères de réussite :**

- [ ] Chaque fichier a une responsabilité claire
- [ ] Les variables sont dans `variables.css`
- [ ] L'ordre des imports est correct
- [ ] Aucun style n'a été perdu dans le découpage

---

## Ce qu'on verra plus tard

Cette approche manuelle fonctionne bien pour des projets simples. Pour des projets plus complexes, des outils automatisent et optimisent ce travail :

- **Sass/SCSS** — Préprocesseur CSS avec imports, variables avancées, mixins
- **PostCSS** — Transformations automatiques du CSS
- **Bundlers** (Vite, Webpack) — Combinent tous les fichiers en un seul optimisé

Pour l'instant, concentre-toi sur la logique d'organisation. Les outils viendront naturellement quand tu en auras besoin.
