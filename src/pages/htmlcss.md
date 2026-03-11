---
layout: ../layouts/MarkdownLayout.astro
title: HTML et CSS
---

# HTML et CSS

Le HTML et CSS sont deux langages essentiels pour le développement web.
Le HTML permet de structurer le contenu d'une page web, tandis que le CSS permet de le styliser.

Souvent on utilise l'image de la maison :

- HTML c'est la structure, les fondations, la charpente et les murs.
- CSS c'est la peinture, le papier peint, la décoration, les finitions.

Cela permet de séparer clairement la structure du contenu de sa présentation, facilitant ainsi la maintenance et la mise à jour du site web.

---

Aujourd'hui nous allons apprendre les bases du HTML et du CSS. Vous allez créer votre première page web en utilisant ces deux langages.

---

## Qu'est-ce que le HTML ?

Le HTML ce sont un ensemble de balises, comme les `<p></p>`, les `<a></a>`, les `<h1></h1>` etc. Il y a aussi des balises dites sémantiques qui sont très importantes : `<header>`, `<main>`, `<aside>`, `<footer>`, `<section>` et `<article>`. Elles permettent de mieux décrire la structure et le contenu d'une page web, améliorant ainsi son accessibilité et son référencement.

Dans le monde du dev on écrit peu du HTML directement. Le code HTML est souvent généré soit côté client, soit côté serveur par d'autres codes, comme le JavaScript ou le PHP entre autres.

### Important

**C'est quoi le client ? C'est quoi le serveur à votre avis ?**

---

## Client vs Serveur

Le **client** c'est la machine de l'utilisateur (votre ordinateur, téléphone, tablette) et le **serveur** c'est la machine dans un data center auquel le client envoie ses requêtes. Le serveur envoie les réponses.

```
┌─────────────┐                      ┌─────────────┐
│   CLIENT    │                      │   SERVEUR   │
│             │   ── Requête HTTP ──>│             │
│ (Navigateur)│                      │(Data center)│
│             │<── Réponse HTML/CSS ─│             │
└─────────────┘                      └─────────────┘
```

**Exemple concret :**

1. Vous tapez `google.com` dans votre navigateur (CLIENT)
2. Votre navigateur envoie une requête au serveur de Google
3. Le serveur répond avec le code HTML/CSS/JS de la page
4. Votre navigateur affiche la page

---

## Les bases du HTML

Le HTML (HyperText Markup Language) est le langage standard pour créer des pages web. Il est composé de balises qui définissent la structure et le contenu d'une page web.

### Structure minimale d'une page HTML

```html
<!DOCTYPE html>
<html lang="fr">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Ma première page HTML</title>
  </head>
  <body>
    <!-- Le contenu visible va ici -->
  </body>
</html>
```

### Balises essentielles

#### Balises de structure

- `<!DOCTYPE html>` : Déclare le type de document et la version de HTML
- `<html>` : Élément racine de la page
- `<head>` : Contient des informations sur la page (titre, métadonnées, etc.)
- `<title>` : Définit le titre de la page (affiché dans l'onglet du navigateur)
- `<body>` : Contient le contenu visible de la page

#### Balises de contenu

- `<h1>` à `<h6>` : Titres de différents niveaux (h1 = le plus important, h6 = le moins important)
- `<p>` : Paragraphe de texte
- `<a href="url">` : Lien hypertexte
- `<img src="image.jpg" alt="description">` : Image
- `<strong>` : Texte important (gras)
- `<em>` : Texte en emphase (italique)

#### Balises de liste

- `<ul>` : Liste non ordonnée (à puces)
- `<ol>` : Liste ordonnée (numérotée)
- `<li>` : Élément de liste

#### Balises sémantiques

- `<header>` : En-tête de la page ou d'une section
- `<main>` : Contenu principal de la page
- `<article>` : Contenu autonome (article de blog, carte produit...)
- `<section>` : Section thématique de contenu
- `<aside>` : Contenu complémentaire (sidebar, encart...)
- `<footer>` : Pied de page

### Exemple complet

```html
<!DOCTYPE html>
<html lang="fr">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Ma première page HTML</title>
  </head>
  <body>
    <header>
      <h1>Bienvenue sur ma page</h1>
      <p>Un site créé par [Votre prénom]</p>
    </header>

    <main>
      <article>
        <h2>À propos de moi</h2>
        <p>Ceci est un paragraphe qui parle de moi.</p>
        <p>
          J'aime <strong>créer des sites web</strong> et
          <em>apprendre de nouvelles choses</em>.
        </p>
      </article>

      <section>
        <h2>Mes hobbies</h2>
        <ul>
          <li>Coder</li>
          <li>Lire</li>
          <li>Jouer aux jeux vidéo</li>
        </ul>
      </section>

      <section>
        <h2>Mes liens</h2>
        <a href="https://www.example.com">Visitez mon site préféré</a>
        <img src="photo.jpg" alt="Ma photo" />
      </section>
    </main>

    <footer>
      <p>Créé en 2024</p>
    </footer>
  </body>
</html>
```

---

## Les bases du CSS

Le CSS (Cascading Style Sheets) permet de styliser les pages HTML. Il contrôle les couleurs, les polices, les espacements, les layouts et bien plus encore.

### Trois façons d'ajouter du CSS

#### 1. CSS inline (dans la balise HTML)

```html
<p style="color: blue; font-size: 18px;">Texte bleu</p>
```

⚠️ **À éviter** : difficile à maintenir

#### 2. CSS interne (dans le `<head>`)

```html
<head>
  <style>
    p {
      color: blue;
      font-size: 18px;
    }
  </style>
</head>
```

✓ **Acceptable** pour les petits projets

#### 3. CSS externe (fichier séparé)

```html
<head>
  <link rel="stylesheet" href="style.css" />
</head>
```

✓ **Recommandé** : meilleure organisation

### Anatomie d'une règle CSS

```css
sélecteur {
  propriété: valeur;
  autre-propriété: autre-valeur;
}
```

**Exemple :**

```css
h1 {
  color: #0066cc;
  font-size: 2rem;
  text-align: center;
}
```

### Les sélecteurs CSS

#### Sélecteur de balise

```css
p {
  color: black;
}
/* Cible toutes les balises <p> */
```

#### Sélecteur de classe

```css
.ma-classe {
  color: red;
}
/* Cible tous les éléments avec class="ma-classe" */
```

```html
<p class="ma-classe">Texte rouge</p>
```

#### Sélecteur d'ID

```css
#mon-id {
  color: green;
}
/* Cible l'élément avec id="mon-id" */
```

```html
<p id="mon-id">Texte vert</p>
```

### Variables CSS

Les variables CSS permettent de réutiliser des valeurs dans tout le code.

```css
:root {
  --couleur-principale: rgb(7, 25, 101);
  --couleur-secondaire: rgb(240, 113, 9);
  --espacement: 2rem;
  --police-titre: "Georgia", serif;
}

body {
  background: var(--couleur-principale);
  padding: var(--espacement);
}

h1 {
  color: var(--couleur-secondaire);
  font-family: var(--police-titre);
}
```

**Avantages :**

- Cohérence visuelle
- Changements rapides (une seule modification)
- Code plus maintenable

### Propriétés CSS essentielles

#### Couleurs

```css
color: #0066cc; /* Texte */
background-color: #f4f4f4; /* Fond */
border-color: red; /* Bordure */
```

#### Typographie

```css
font-family: Arial, sans-serif;
font-size: 18px;
font-weight: bold; /* normal, bold, 100-900 */
text-align: center; /* left, center, right, justify */
line-height: 1.6; /* Hauteur de ligne */
letter-spacing: 2px; /* Espacement entre lettres */
```

#### Espacements

```css
padding: 20px; /* Espace intérieur */
margin: 20px; /* Espace extérieur */
gap: 1rem; /* Espace entre éléments flex/grid */

/* Détail par côté */
padding-top: 10px;
padding-right: 20px;
padding-bottom: 10px;
padding-left: 20px;

/* Raccourci */
padding: 10px 20px; /* haut/bas  gauche/droite */
padding: 10px 20px 15px 5px; /* haut droite bas gauche */
```

#### Bordures et coins

```css
border: 2px solid #333;
border-radius: 10px; /* Coins arrondis */
box-shadow: 0 4px 8px rgba(0, 0, 0, 0.1); /* Ombre portée */
```

#### Dimensions

```css
width: 300px;
max-width: 100%; /* Largeur maximale */
height: 200px;
min-height: 100vh; /* 100% de la hauteur de l'écran */
```

### La méthode CUBE CSS

CUBE CSS est une méthodologie pour organiser son code CSS de manière claire et maintenable.

#### **C** = Composition (Layout)

Classes qui définissent la structure et le positionnement.

```css
.stack {
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.cluster {
  display: flex;
  flex-wrap: wrap;
  gap: 1rem;
}

.center {
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 100vh;
}
```

#### **U** = Utility (Classes utilitaires)

Classes réutilisables pour des modifications rapides.

```css
.text-center {
  text-align: center;
}
.mt-1 {
  margin-top: 1rem;
}
.mt-2 {
  margin-top: 2rem;
}
.p-2 {
  padding: 2rem;
}
.bold {
  font-weight: bold;
}
```

#### **B** = Block (Composants)

Styles pour des composants spécifiques.

```css
.card {
  background: white;
  padding: 1.5rem;
  border-radius: 10px;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
}

.bouton {
  padding: 0.8rem 1.5rem;
  border: none;
  border-radius: 5px;
  background: var(--couleur-principale);
  color: white;
}
```

#### **E** = Exception (Variations)

Modifications d'un composant pour des cas particuliers.

```css
.card--highlight {
  border: 3px solid var(--couleur-principale);
  background: #f0f0ff;
}

.bouton--large {
  padding: 1.2rem 2rem;
  font-size: 1.2rem;
}
```

### Flexbox : Layout flexible

Flexbox permet d'organiser les éléments de manière flexible.

```css
.container {
  display: flex; /* Active flexbox */
  gap: 1rem; /* Espace entre les éléments */
  justify-content: center; /* Alignement horizontal */
  align-items: center; /* Alignement vertical */
  flex-wrap: wrap; /* Retour à la ligne si nécessaire */
}

.item {
  flex: 1; /* Prend l'espace disponible */
}
```

**Propriétés justify-content :**

- `flex-start` : aligné à gauche
- `center` : centré
- `flex-end` : aligné à droite
- `space-between` : espace entre les éléments
- `space-around` : espace autour des éléments

**Propriétés align-items :**

- `flex-start` : aligné en haut
- `center` : centré verticalement
- `flex-end` : aligné en bas
- `stretch` : étire les éléments

### Exemple complet HTML + CSS

**index.html**

```html
<!DOCTYPE html>
<html lang="fr">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Mon Portfolio</title>
    <style>
      :root {
        --couleur-principale: rgb(7, 25, 101);
        --couleur-secondaire: rgb(240, 113, 9);
        --espacement: 2rem;
      }

      body {
        font-family: Arial, sans-serif;
        background: linear-gradient(
          135deg,
          var(--couleur-principale),
          var(--couleur-secondaire)
        );
        color: white;
        padding: var(--espacement);
        margin: 0;
      }

      .container {
        max-width: 800px;
        margin: 0 auto;
      }

      h1 {
        font-size: 3rem;
        text-align: center;
        margin-bottom: 1rem;
      }

      .grille {
        display: flex;
        gap: 2rem;
        flex-wrap: wrap;
        margin-top: 3rem;
      }

      .card {
        flex: 1 1 250px;
        background: rgba(255, 255, 255, 0.1);
        padding: 1.5rem;
        border-radius: 15px;
        backdrop-filter: blur(10px);
      }

      .card h2 {
        margin-top: 0;
      }
    </style>
  </head>
  <body>
    <div class="container">
      <header>
        <h1>Mon Portfolio</h1>
        <p style="text-align: center;">Bienvenue sur mon site</p>
      </header>

      <main>
        <div class="grille">
          <div class="card">
            <h2>Design</h2>
            <p>Je crée des interfaces modernes et accessibles.</p>
          </div>
          <div class="card">
            <h2>Code</h2>
            <p>Je développe des sites web performants.</p>
          </div>
          <div class="card">
            <h2>Créativité</h2>
            <p>J'expérimente de nouvelles idées.</p>
          </div>
        </div>
      </main>
    </div>
  </body>
</html>
```

---

## Ressources utiles

### Documentation

- [MDN Web Docs](https://developer.mozilla.org/fr/) - Documentation complète HTML/CSS
- [Google Fonts](https://fonts.google.com/) - Polices gratuites

### Outils

- [Coolors.co](https://coolors.co/) - Générateur de palettes de couleurs
- [CSS Gradient](https://cssgradient.io/) - Générateur de dégradés
- [Can I Use](https://caniuse.com/) - Compatibilité des propriétés CSS

### Inspiration

- [HTML Energy](https://html.energy/) - Sites web créatifs et minimalistes
- [Brutalist Websites](https://brutalistwebsites.com/) - Design brutaliste
- [CodePen](https://codepen.io/) - Exemples de code en ligne

---

## À vous de jouer !

Maintenant que vous connaissez les bases, créez votre première page web en appliquant ce que vous avez appris :

1. ✅ Créez un fichier `index.html`
2. ✅ Utilisez les balises sémantiques (`<header>`, `<main>`, `<footer>`)
3. ✅ Ajoutez du contenu personnel
4. ✅ Stylisez avec CSS (variables, CUBE, Flexbox)
5. ✅ Déployez sur Netlify
6. ✅ Partagez votre URL !
