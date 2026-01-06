---
layout: ../../layouts/MarkdownLayout.astro
title: Responsive Design - Adapter son site a tous les ecrans
---

# Responsive Design — Adapter son site à tous les écrans

## Pourquoi le responsive ?

En 2024, plus de **60% du trafic web** vient des mobiles. Un site qui ne s'adapte pas aux petits écrans perd la majorité de ses visiteurs.

Le **responsive design** consiste à créer des sites qui s'adaptent automatiquement à la taille de l'écran : téléphone, tablette, ordinateur, grand écran.

---

## Le viewport — point de départ obligatoire

Sans cette ligne dans ton `<head>`, rien ne fonctionnera correctement sur mobile :

```html
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```

**Que fait cette ligne ?**

| Paramètre | Effet |
|-----------|-------|
| `width=device-width` | La page fait la largeur de l'écran (pas un zoom arrière) |
| `initial-scale=1.0` | Pas de zoom par défaut |

Sans cette balise, les navigateurs mobiles affichent ta page comme si elle faisait 980px de large, puis la réduisent — texte minuscule, navigation impossible.

---

## Approche Mobile-First

### Le principe

**Mobile-first** signifie : écrire d'abord le CSS pour les petits écrans, puis ajouter des styles pour les grands écrans.

```css
/* Style de base (mobile) */
.container {
  padding: 1rem;
}

/* À partir de 768px (tablette) */
@media (min-width: 768px) {
  .container {
    padding: 2rem;
  }
}

/* À partir de 1024px (desktop) */
@media (min-width: 1024px) {
  .container {
    padding: 3rem;
    max-width: 1200px;
    margin: 0 auto;
  }
}
```

### Pourquoi mobile-first ?

1. **Performance** — Les mobiles chargent moins de CSS (pas de surcharge à annuler)
2. **Priorité au contenu** — On se concentre sur l'essentiel d'abord
3. **Progressive enhancement** — On ajoute des fonctionnalités, on n'en retire pas

### L'erreur classique : Desktop-first

```css
/* ❌ Desktop-first — à éviter */
.navigation {
  display: flex;
  gap: 2rem;
}

@media (max-width: 768px) {
  .navigation {
    flex-direction: column;
    gap: 0.5rem;
  }
}
```

Ça fonctionne, mais tu écris plus de code et tu dois "défaire" des styles sur mobile.

---

## Media Queries — Les bases

### Syntaxe

```css
@media (condition) {
  /* Styles appliqués si la condition est vraie */
}
```

### Conditions courantes

```css
/* Largeur minimale (mobile-first) */
@media (min-width: 768px) { }

/* Largeur maximale (desktop-first) */
@media (max-width: 767px) { }

/* Plage de largeurs */
@media (min-width: 768px) and (max-width: 1023px) { }

/* Orientation */
@media (orientation: landscape) { }
@media (orientation: portrait) { }

/* Préférence utilisateur : mode sombre */
@media (prefers-color-scheme: dark) { }

/* Préférence utilisateur : réduire les animations */
@media (prefers-reduced-motion: reduce) { }
```

### Breakpoints recommandés

Il n'y a pas de breakpoints "officiels", mais voici des valeurs courantes :

| Nom | Largeur | Appareils typiques |
|-----|---------|-------------------|
| `sm` | 640px | Grands téléphones |
| `md` | 768px | Tablettes portrait |
| `lg` | 1024px | Tablettes paysage, petits laptops |
| `xl` | 1280px | Desktops |
| `2xl` | 1536px | Grands écrans |

**Conseil :** Ne te fixe pas sur des valeurs exactes. Ajoute un breakpoint quand ton design "casse", pas à des largeurs arbitraires.

---

## Exemple complet avec Media Queries

```css
/* === BASE (Mobile) === */
body {
  font-family: system-ui, sans-serif;
  line-height: 1.6;
  padding: 1rem;
}

.header {
  text-align: center;
  margin-bottom: 2rem;
}

.navigation {
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}

.navigation a {
  padding: 0.75rem;
  background: #f5f5f5;
  text-decoration: none;
  border-radius: 4px;
}

.grid {
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.card {
  padding: 1rem;
  background: white;
  border: 1px solid #e5e5e5;
  border-radius: 8px;
}

/* === TABLETTE (768px+) === */
@media (min-width: 768px) {
  body {
    padding: 2rem;
  }

  .header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    text-align: left;
  }

  .navigation {
    flex-direction: row;
    gap: 1rem;
  }

  .navigation a {
    background: transparent;
  }

  .grid {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 1.5rem;
  }
}

/* === DESKTOP (1024px+) === */
@media (min-width: 1024px) {
  body {
    max-width: 1200px;
    margin: 0 auto;
    padding: 3rem;
  }

  .grid {
    grid-template-columns: repeat(3, 1fr);
    gap: 2rem;
  }

  .card {
    padding: 1.5rem;
  }
}
```

---

## CSS Moderne — Au-delà des Media Queries

Les media queries fonctionnent, mais le CSS moderne offre des approches plus élégantes pour beaucoup de cas.

### 1. Unités relatives au viewport

```css
/* vw = viewport width, vh = viewport height */
.hero {
  min-height: 100vh;      /* Pleine hauteur d'écran */
  padding: 5vw;           /* Padding proportionnel à la largeur */
}

h1 {
  font-size: 8vw;         /* Texte qui grandit avec l'écran */
}
```

**Problème :** `8vw` peut devenir énorme sur grand écran ou minuscule sur mobile.

### 2. clamp() — Valeurs fluides avec limites

`clamp(min, idéal, max)` définit une valeur qui s'adapte, avec des bornes.

```css
h1 {
  /* Minimum 1.5rem, idéal 5vw, maximum 3rem */
  font-size: clamp(1.5rem, 5vw, 3rem);
}

.container {
  /* Largeur fluide entre 300px et 1200px */
  width: clamp(300px, 90%, 1200px);
  
  /* Padding fluide */
  padding: clamp(1rem, 3vw, 3rem);
}

p {
  /* Taille de texte fluide */
  font-size: clamp(1rem, 2.5vw, 1.25rem);
}
```

**Avantage :** Un seul style, pas de media query nécessaire.

### 3. min() et max()

```css
.container {
  /* Le plus petit entre 90% et 1200px */
  width: min(90%, 1200px);
  
  /* Équivalent à max-width: 1200px avec width: 90% */
}

.sidebar {
  /* Au moins 250px, au plus 30% */
  width: max(250px, 30%);
}
```

### 4. Grilles auto-adaptatives

Pas besoin de media queries pour une grille responsive :

```css
.grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: 1.5rem;
}
```

**Comment ça marche :**
- `auto-fit` : Remplit l'espace disponible
- `minmax(300px, 1fr)` : Chaque colonne fait au moins 300px, au plus une fraction égale
- Résultat : 1 colonne sur mobile, 2 sur tablette, 3+ sur desktop — automatiquement

### 5. Flexbox avec wrap

```css
.cards {
  display: flex;
  flex-wrap: wrap;
  gap: 1rem;
}

.card {
  flex: 1 1 300px;  /* Grandit, rétrécit, base de 300px */
}
```

Les cartes s'organisent automatiquement selon l'espace disponible.

---

## Container Queries — Le futur (disponible maintenant)

### Le problème des Media Queries

Les media queries réagissent à la **taille du viewport** (l'écran entier). Mais un composant peut être dans une sidebar étroite sur un grand écran :

```
┌─────────────────────────────────────┐
│  ┌────────┐  ┌───────────────────┐  │
│  │Sidebar │  │   Contenu         │  │
│  │ étroit │  │   large           │  │
│  │        │  │                   │  │
│  │ Card ? │  │   Card            │  │
│  └────────┘  └───────────────────┘  │
└─────────────────────────────────────┘
       ↑                    ↑
   300px de large      800px de large
```

Avec `@media (min-width: 1024px)`, les deux cards auraient le même style "desktop" — alors que la card de la sidebar devrait rester compacte.

### La solution : Container Queries

Les container queries réagissent à la **taille du conteneur parent**, pas du viewport.

```css
/* 1. Définir un conteneur */
.card-wrapper {
  container-type: inline-size;
}

/* 2. Styles de base (petit conteneur) */
.card {
  padding: 1rem;
}

.card__image {
  width: 100%;
  aspect-ratio: 16/9;
}

.card__content {
  margin-top: 1rem;
}

/* 3. Quand le CONTENEUR fait plus de 400px */
@container (min-width: 400px) {
  .card {
    display: grid;
    grid-template-columns: 150px 1fr;
    gap: 1rem;
  }

  .card__image {
    aspect-ratio: 1;
  }

  .card__content {
    margin-top: 0;
  }
}
```

Maintenant, la card s'adapte à son conteneur, peu importe la taille de l'écran.

### Syntaxe complète

```css
/* Définir le conteneur */
.parent {
  container-type: inline-size;  /* Surveille la largeur */
  container-name: card;         /* Nom optionnel */
}

/* Raccourci */
.parent {
  container: card / inline-size;
}

/* Query sur n'importe quel conteneur ancêtre */
@container (min-width: 500px) {
  .child { }
}

/* Query sur un conteneur nommé */
@container card (min-width: 500px) {
  .child { }
}
```

---

## Récapitulatif : quelle approche utiliser ?

| Situation | Approche recommandée |
|-----------|---------------------|
| Layout global de page | Media queries (`@media`) |
| Composant réutilisable | Container queries (`@container`) |
| Typographie fluide | `clamp()` |
| Grille de cards | `grid` + `auto-fit` + `minmax()` |
| Navigation | Media queries (changement de structure) |
| Espacements fluides | `clamp()` ou unités `vw` |

**Règle générale :** Commence par les solutions CSS intrinsèques (`clamp`, `auto-fit`, flexbox). Ajoute des media/container queries seulement quand tu as besoin de changer la structure.

---

## Bonnes pratiques

### 1. Teste sur de vrais appareils

Les émulateurs des DevTools sont utiles, mais ne remplacent pas un test sur un vrai téléphone. Les interactions tactiles, la vitesse de connexion, la lisibilité réelle — tout ça ne se voit qu'en conditions réelles.

### 2. Ne cache pas le contenu sur mobile

```css
/* ❌ Mauvais — le contenu existe mais est inaccessible */
.sidebar {
  display: none;
}

@media (min-width: 1024px) {
  .sidebar {
    display: block;
  }
}
```

Si un contenu est important, trouve un moyen de l'afficher sur mobile (menu hamburger, accordéon, etc.). Sinon, questionne sa nécessité.

### 3. Tailles tactiles minimales

Les doigts sont moins précis que les curseurs. Apple et Google recommandent **44x44 pixels minimum** pour les zones tactiles :

```css
.button,
.nav-link {
  min-height: 44px;
  min-width: 44px;
  padding: 0.75rem 1rem;
}
```

### 4. Respecte les préférences utilisateur

```css
/* Mode sombre automatique */
@media (prefers-color-scheme: dark) {
  :root {
    --couleur-fond: #1a1a1a;
    --couleur-texte: #f0f0f0;
  }
}

/* Réduire les animations si demandé */
@media (prefers-reduced-motion: reduce) {
  *,
  *::before,
  *::after {
    animation-duration: 0.01ms !important;
    transition-duration: 0.01ms !important;
  }
}
```

---

## Exercice pratique

Crée une page avec :

1. Un header avec logo et navigation
   - Mobile : logo centré, navigation en colonne
   - Desktop : logo à gauche, navigation à droite en ligne

2. Une grille de 6 cards
   - Utilise `grid` + `auto-fit` + `minmax()` (pas de media query)

3. Un texte avec titre
   - Utilise `clamp()` pour une typographie fluide

4. **Bonus** : Transforme les cards en composants avec container queries

**Critères de réussite :**
- [ ] La balise viewport est présente
- [ ] Le site est lisible sur un écran de 320px de large
- [ ] La navigation change de layout entre mobile et desktop
- [ ] La grille s'adapte automatiquement (sans media query)
- [ ] Le texte reste lisible à toutes les tailles

---

## Ressources

- [Guide Responsive Design (MDN)](https://developer.mozilla.org/fr/docs/Learn/CSS/CSS_layout/Responsive_Design)
- [Container Queries (MDN)](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_containment/Container_queries)
- [Utilitaire clamp() (Utopia)](https://utopia.fyi/type/calculator/) — Générateur de typographie fluide
- [Responsively App](https://responsively.app/) — Tester plusieurs tailles simultanément
