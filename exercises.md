# Exercices pratiques

Ces exercices suivent la progression du cours. Fais-les dans l'ordre — chaque exercice construit sur le précédent.

---

## Exercice 1 — Structure de projet

**Objectif :** Créer une arborescence de projet propre

**Durée estimée :** 15 minutes

### Consignes

1. Crée cette structure de dossiers sur ton ordinateur :

```
portfolio/
├── index.html
├── css/
│   └── style.css
├── assets/
│   └── images/
└── pages/
    └── contact.html
```

2. Dans le terminal, utilise uniquement les commandes CLI :
   - `mkdir` pour créer les dossiers
   - `touch` pour créer les fichiers vides

3. Vérifie ta structure avec `ls -R portfolio/` (Mac/Linux) ou `tree portfolio` (si installé)

### Critères de réussite

- [ ] Tous les dossiers existent
- [ ] Les fichiers sont aux bons endroits
- [ ] Tu as utilisé le terminal (pas le finder/explorateur)

---

## Exercice 2 — Page HTML de base

**Objectif :** Écrire une page HTML valide avec balises sémantiques

**Durée estimée :** 30 minutes

### Consignes

Dans le fichier `index.html` créé à l'exercice 1, écris une page qui contient :

1. La structure HTML5 complète (`<!DOCTYPE>`, `<html>`, `<head>`, `<body>`)
2. Les métadonnées obligatoires (`charset`, `viewport`, `title`)
3. Un `<header>` avec :
   - Un titre `<h1>` (ton prénom ou pseudo)
   - Une navigation `<nav>` avec 3 liens (Accueil, Projets, Contact)
4. Un `<main>` avec :
   - Une `<section>` "À propos" contenant un `<h2>` et 2 paragraphes
   - Une `<section>` "Compétences" contenant un `<h2>` et une liste `<ul>` de 5 éléments
5. Un `<footer>` avec un paragraphe (année + ton nom)

### Contraintes

- **Pas de CSS** pour cet exercice
- Tous les liens peuvent pointer vers `#` pour l'instant
- Utilise les balises sémantiques appropriées

### Critères de réussite

- [ ] La page s'affiche sans erreur dans le navigateur
- [ ] Le titre apparaît dans l'onglet
- [ ] La hiérarchie des titres est respectée (h1 → h2)
- [ ] Les balises sémantiques sont utilisées (`header`, `main`, `footer`, `section`, `nav`)

### Validation

Copie ton code dans le [validateur W3C](https://validator.w3.org/#validate_by_input) — corrige les erreurs s'il y en a.

---

## Exercice 3 — Premiers styles CSS

**Objectif :** Lier un fichier CSS et appliquer des styles de base

**Durée estimée :** 30 minutes

### Consignes

1. Lie le fichier `css/style.css` à ton `index.html`

2. Dans `style.css`, ajoute :

**Reset minimal :**
```css
* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}
```

**Styles du body :**
- Une police de caractères (`system-ui, sans-serif`)
- Une hauteur de ligne de 1.6
- Une couleur de texte (pas noir pur, plutôt `#333`)
- Une couleur de fond légère

**Styles des titres :**
- Le `h1` : taille 2rem minimum
- Les `h2` : une couleur différente du texte normal

**Styles des liens :**
- Une couleur personnalisée
- Supprime le soulignement par défaut
- Ajoute un soulignement au survol (`:hover`)

### Critères de réussite

- [ ] Le CSS est dans un fichier séparé (pas dans le HTML)
- [ ] Le lien `<link>` utilise le bon chemin relatif
- [ ] Les styles s'appliquent correctement
- [ ] Les liens changent d'apparence au survol

---

## Exercice 4 — Variables CSS

**Objectif :** Centraliser les valeurs avec des custom properties

**Durée estimée :** 20 minutes

### Consignes

1. Au début de ton fichier `style.css`, crée un bloc `:root` avec ces variables :
   - `--couleur-primaire` : ta couleur principale
   - `--couleur-texte` : couleur du texte
   - `--couleur-fond` : couleur de fond
   - `--police` : ta police de caractères
   - `--espacement` : un espacement de base (ex: 1rem)

2. Remplace toutes les valeurs "en dur" par des appels à `var()`

3. Teste : change `--couleur-primaire` — tous les éléments concernés doivent changer

### Critères de réussite

- [ ] Au moins 5 variables définies dans `:root`
- [ ] Aucune couleur "en dur" dans le reste du CSS
- [ ] Changer une variable impacte plusieurs éléments

---

## Exercice 5 — Layout avec Flexbox

**Objectif :** Créer un header et une grille de cartes avec Flexbox

**Durée estimée :** 45 minutes

### Consignes

**Partie 1 — Header**

Style le `<header>` pour que :
- Le titre soit à gauche
- La navigation soit à droite
- Les éléments soient alignés verticalement au centre
- Il y ait un padding confortable

**Partie 2 — Grille de projets**

1. Dans ton HTML, ajoute une section "Projets" avec 4 cartes :

```html
<section id="projets">
  <h2>Mes projets</h2>
  <div class="grille">
    <article class="carte">
      <h3>Projet 1</h3>
      <p>Description courte du projet.</p>
    </article>
    <!-- 3 autres cartes -->
  </div>
</section>
```

2. Style la grille pour que :
   - Les cartes soient côte à côte
   - Il y ait un espace entre les cartes (`gap`)
   - Les cartes passent à la ligne si nécessaire (`flex-wrap`)
   - Chaque carte ait un fond, un padding et des coins arrondis

### Critères de réussite

- [ ] Le header a le titre à gauche, la nav à droite
- [ ] Les 4 cartes sont en grille
- [ ] Les cartes s'adaptent (2x2 ou 4x1 selon la largeur)
- [ ] Le design est visuellement propre

---

## Exercice 6 — Responsive design

**Objectif :** Adapter le site aux différentes tailles d'écran

**Durée estimée :** 45 minutes

### Consignes

**Partie 1 — Mobile first**

Réécris ton CSS en partant du mobile :
- Le header : titre et nav empilés verticalement sur mobile
- La grille : une seule colonne sur mobile

**Partie 2 — Media queries**

Ajoute des breakpoints pour :
- **768px+** : header en ligne (titre à gauche, nav à droite)
- **768px+** : grille en 2 colonnes

**Partie 3 — Typographie fluide**

Utilise `clamp()` pour :
- Le `h1` : minimum 1.5rem, maximum 3rem
- Le padding du `main` : minimum 1rem, maximum 3rem

### Critères de réussite

- [ ] Sur mobile (< 768px) : header empilé, grille en 1 colonne
- [ ] Sur tablette/desktop (≥ 768px) : header en ligne, grille en 2+ colonnes
- [ ] La typographie s'adapte fluidement (pas de "saut" brutal)

### Test

Utilise les DevTools (F12) → icône mobile pour tester différentes largeurs.

---

## Exercice 7 — Plusieurs fichiers CSS

**Objectif :** Organiser le CSS en fichiers séparés

**Durée estimée :** 30 minutes

### Consignes

1. Restructure ton dossier CSS :

```
css/
├── style.css       ← fichier principal (imports)
├── variables.css   ← variables uniquement
├── base.css        ← reset + styles de base (body, titres, liens)
├── layout.css      ← header, main, footer, grille
└── components.css  ← cartes, boutons
```

2. Déplace le code approprié dans chaque fichier

3. Dans `style.css`, importe les autres fichiers avec `@import` :

```css
@import url('variables.css');
@import url('base.css');
@import url('layout.css');
@import url('components.css');
```

4. Vérifie que tout fonctionne toujours

### Critères de réussite

- [ ] Au moins 4 fichiers CSS
- [ ] Chaque fichier a une responsabilité claire
- [ ] Un seul `<link>` dans le HTML (vers `style.css`)
- [ ] Le site s'affiche comme avant

---

## Exercice 8 — Premier commit Git

**Objectif :** Versionner le projet avec Git

**Durée estimée :** 20 minutes

### Consignes

1. Dans le dossier `portfolio/`, initialise Git :
   ```bash
   git init
   ```

2. Crée un fichier `.gitignore` avec :
   ```
   .DS_Store
   Thumbs.db
   ```

3. Vérifie l'état avec `git status`

4. Ajoute tous les fichiers :
   ```bash
   git add .
   ```

5. Crée ton premier commit :
   ```bash
   git commit -m "Premier commit - structure du portfolio"
   ```

6. Vérifie l'historique avec `git log --oneline`

### Critères de réussite

- [ ] Le dossier `.git/` existe
- [ ] Le `.gitignore` est présent
- [ ] Le commit apparaît dans `git log`
- [ ] Le message de commit est clair

---

## Exercice 9 — Publier sur GitHub

**Objectif :** Mettre le projet en ligne

**Durée estimée :** 20 minutes

### Consignes

1. Crée un compte GitHub si ce n'est pas fait

2. Crée un nouveau repository (nom : `portfolio`)
   - Ne coche pas "Add README" (tu en as déjà un)

3. Suis les instructions GitHub pour lier ton repo local :
   ```bash
   git remote add origin https://github.com/TON-PSEUDO/portfolio.git
   git branch -M main
   git push -u origin main
   ```

4. Rafraîchis la page GitHub — ton code doit apparaître

### Bonus — Mise en ligne avec GitHub Pages

1. Va dans Settings → Pages
2. Source : "Deploy from a branch"
3. Branch : `main`, dossier : `/ (root)`
4. Attends 2-3 minutes
5. Ton site est en ligne à `https://TON-PSEUDO.github.io/portfolio/`

### Critères de réussite

- [ ] Le code est visible sur GitHub
- [ ] (Bonus) Le site est accessible via GitHub Pages

---

## Exercice 10 — Projet final

**Objectif :** Créer un portfolio complet en autonomie

**Durée estimée :** 2-3 heures

### Consignes

Reprends tout ce que tu as appris pour créer un portfolio personnel complet :

1. **3 pages minimum** : Accueil, Projets, Contact
2. **Navigation fonctionnelle** entre les pages
3. **Design responsive** (mobile + desktop)
4. **CSS organisé** en plusieurs fichiers
5. **Variables CSS** pour les couleurs et espacements
6. **Versionné avec Git** (plusieurs commits avec messages clairs)
7. **Publié** sur GitHub Pages

### Contenu suggéré

- **Accueil** : présentation, photo/avatar, liens sociaux
- **Projets** : grille de 4-6 projets (vrais ou fictifs) avec image, titre, description
- **Contact** : informations de contact, formulaire (HTML uniquement, pas de backend)

### Critères de réussite

- [ ] 3 pages qui fonctionnent
- [ ] Navigation cohérente sur toutes les pages
- [ ] Responsive (teste sur mobile)
- [ ] Au moins 5 commits Git avec messages clairs
- [ ] En ligne sur GitHub Pages
- [ ] Code validé par le W3C (0 erreur)

---

## Barème d'auto-évaluation

| Critère | Points |
|---------|--------|
| Structure HTML sémantique | /20 |
| CSS organisé (variables, fichiers séparés) | /20 |
| Responsive design fonctionnel | /20 |
| Utilisation correcte de Git | /15 |
| Qualité visuelle / cohérence | /15 |
| Code propre et validé | /10 |
| **Total** | **/100** |
