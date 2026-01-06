---
layout: ../../layouts/MarkdownLayout.astro
title: Variables CSS (Custom Properties)
---

# Variables CSS (Custom Properties)

## Le problème

Imaginons ce CSS :

```css
h1 {
  color: #0066cc;
}

a {
  color: #0066cc;
}

button {
  background-color: #0066cc;
}

.card {
  border: 2px solid #0066cc;
}
```

La couleur `#0066cc` apparaît 4 fois. Maintenant, le client veut changer cette couleur en `#0055aa`. Tu dois :
1. Chercher toutes les occurrences
2. Les remplacer une par une
3. Espérer n'en avoir oublié aucune

Avec 10 fichiers CSS et des centaines de lignes, c'est fastidieux et source d'erreurs.

---

## La solution : les variables CSS

Les **variables CSS** (officiellement appelées *Custom Properties*) permettent de définir une valeur une seule fois et de la réutiliser partout.

```css
:root {
  --couleur-principale: #0066cc;
}

h1 {
  color: var(--couleur-principale);
}

a {
  color: var(--couleur-principale);
}

button {
  background-color: var(--couleur-principale);
}

.card {
  border: 2px solid var(--couleur-principale);
}
```

Pour changer la couleur partout, tu modifies **une seule ligne**.

---

## Syntaxe

### Déclarer une variable

```css
:root {
  --nom-de-la-variable: valeur;
}
```

- Le nom **doit** commencer par `--` (deux tirets)
- Utilise le `kebab-case` : `--ma-variable`, pas `--maVariable`
- `:root` signifie "à la racine du document" — la variable sera accessible partout

### Utiliser une variable

```css
propriété: var(--nom-de-la-variable);
```

La fonction `var()` récupère la valeur de la variable.

### Valeur de secours (fallback)

```css
color: var(--couleur-texte, black);
```

Si `--couleur-texte` n'existe pas, `black` sera utilisé. Utile pour la robustesse du code.

---

## Que mettre dans des variables ?

### Couleurs — le cas le plus courant

```css
:root {
  /* Couleurs principales */
  --couleur-primaire: #0066cc;
  --couleur-secondaire: #ff6600;
  --couleur-accent: #00cc66;

  /* Couleurs de texte */
  --couleur-texte: #333333;
  --couleur-texte-clair: #666666;

  /* Couleurs de fond */
  --couleur-fond: #ffffff;
  --couleur-fond-alt: #f5f5f5;

  /* Couleurs d'état */
  --couleur-succes: #28a745;
  --couleur-erreur: #dc3545;
  --couleur-attention: #ffc107;
}
```

### Espacements

```css
:root {
  --espacement-xs: 0.25rem;   /* 4px */
  --espacement-sm: 0.5rem;    /* 8px */
  --espacement-md: 1rem;      /* 16px */
  --espacement-lg: 2rem;      /* 32px */
  --espacement-xl: 4rem;      /* 64px */
}

.card {
  padding: var(--espacement-md);
  margin-bottom: var(--espacement-lg);
}
```

### Typographie

```css
:root {
  --police-principale: system-ui, -apple-system, sans-serif;
  --police-titres: Georgia, serif;
  --police-code: "Fira Code", monospace;

  --taille-base: 1rem;
  --taille-petite: 0.875rem;
  --taille-grande: 1.25rem;
  --taille-h1: 2.5rem;
  --taille-h2: 2rem;
  --taille-h3: 1.5rem;
}
```

### Autres valeurs

```css
:root {
  --rayon-bordure: 8px;
  --ombre-legere: 0 2px 4px rgba(0, 0, 0, 0.1);
  --ombre-forte: 0 4px 12px rgba(0, 0, 0, 0.15);
  --transition: 0.2s ease-in-out;
  --largeur-max: 1200px;
}
```

---

## Organisation recommandée

Regroupe tes variables par catégorie avec des commentaires :

```css
:root {
  /* ==================
     COULEURS
     ================== */
  --couleur-primaire: #0066cc;
  --couleur-secondaire: #ff6600;
  --couleur-texte: #333;
  --couleur-fond: #fff;

  /* ==================
     TYPOGRAPHIE
     ================== */
  --police-base: system-ui, sans-serif;
  --taille-base: 1rem;
  --hauteur-ligne: 1.6;

  /* ==================
     ESPACEMENTS
     ================== */
  --espace-sm: 0.5rem;
  --espace-md: 1rem;
  --espace-lg: 2rem;

  /* ==================
     COMPOSANTS
     ================== */
  --rayon: 8px;
  --ombre: 0 2px 8px rgba(0, 0, 0, 0.1);
}
```

---

## Exemple complet

**variables.css** (ou au début de ton fichier CSS)
```css
:root {
  /* Couleurs */
  --primaire: #2563eb;
  --primaire-hover: #1d4ed8;
  --texte: #1f2937;
  --texte-secondaire: #6b7280;
  --fond: #ffffff;
  --fond-alt: #f3f4f6;
  --bordure: #e5e7eb;

  /* Espacements */
  --espace-1: 0.25rem;
  --espace-2: 0.5rem;
  --espace-3: 1rem;
  --espace-4: 1.5rem;
  --espace-5: 2rem;

  /* Typographie */
  --police: system-ui, sans-serif;
  --taille-sm: 0.875rem;
  --taille-base: 1rem;
  --taille-lg: 1.125rem;
  --taille-xl: 1.25rem;
  --taille-2xl: 1.5rem;

  /* Divers */
  --rayon: 0.5rem;
  --transition: 150ms ease;
}
```

**style.css**
```css
body {
  font-family: var(--police);
  font-size: var(--taille-base);
  color: var(--texte);
  background-color: var(--fond);
  line-height: 1.6;
}

h1, h2, h3 {
  color: var(--texte);
  margin-bottom: var(--espace-3);
}

h1 { font-size: var(--taille-2xl); }
h2 { font-size: var(--taille-xl); }
h3 { font-size: var(--taille-lg); }

a {
  color: var(--primaire);
  transition: color var(--transition);
}

a:hover {
  color: var(--primaire-hover);
}

.card {
  background: var(--fond);
  border: 1px solid var(--bordure);
  border-radius: var(--rayon);
  padding: var(--espace-4);
}

.bouton {
  background: var(--primaire);
  color: white;
  padding: var(--espace-2) var(--espace-4);
  border: none;
  border-radius: var(--rayon);
  cursor: pointer;
  transition: background var(--transition);
}

.bouton:hover {
  background: var(--primaire-hover);
}
```

---

## Avantages des variables CSS

| Avantage | Explication |
|----------|-------------|
| **Cohérence** | Les mêmes valeurs sont utilisées partout |
| **Maintenabilité** | Un changement = une seule modification |
| **Lisibilité** | `var(--primaire)` est plus explicite que `#2563eb` |
| **Thèmes** | Facile de créer un mode sombre (voir ci-dessous) |

---

## Bonus : créer un mode sombre

Les variables CSS rendent les thèmes triviaux :

```css
:root {
  --texte: #1f2937;
  --fond: #ffffff;
}

@media (prefers-color-scheme: dark) {
  :root {
    --texte: #f3f4f6;
    --fond: #111827;
  }
}
```

Le navigateur détecte la préférence système de l'utilisateur et applique automatiquement les bonnes couleurs.

---

## Erreurs courantes

### ❌ Oublier les deux tirets

```css
/* Faux */
:root {
  couleur-primaire: #0066cc;
}

/* Correct */
:root {
  --couleur-primaire: #0066cc;
}
```

### ❌ Oublier `var()`

```css
/* Faux — la variable ne sera pas interprétée */
h1 {
  color: --couleur-primaire;
}

/* Correct */
h1 {
  color: var(--couleur-primaire);
}
```

### ❌ Définir les variables ailleurs que dans `:root`

C'est possible (les variables ont une portée), mais pour débuter, mets tout dans `:root` pour qu'elles soient accessibles partout.

---

## Exercice pratique

1. Crée un fichier `style.css`
2. Définis ces variables dans `:root` :
   - Une couleur principale
   - Une couleur de texte
   - Une couleur de fond
   - Un espacement de base
   - Une police de caractères
3. Utilise ces variables pour styliser :
   - Le `body` (fond, texte, police)
   - Les titres `h1` et `h2` (couleur principale)
   - Un élément `.carte` avec padding et bordure

**Critères de réussite :**
- [ ] Toutes les variables sont dans `:root`
- [ ] Aucune couleur "en dur" dans le reste du CSS
- [ ] En changeant `--couleur-principale`, tous les éléments concernés changent

---

## Ressources

- [Variables CSS (MDN)](https://developer.mozilla.org/fr/docs/Web/CSS/Using_CSS_custom_properties)
- [Guide complet (CSS-Tricks)](https://css-tricks.com/a-complete-guide-to-custom-properties/)
