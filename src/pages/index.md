---
layout: ../layouts/MarkdownLayout.astro
title: Introduction au developpement web
---

# Introduction au développement web

## Bienvenue

Ce cours t'apprendra à fabriquer des pages web avec HTML et CSS. Tu découvriras aussi le terminal (CLI), les bases de Git, et comment structurer un projet.

Le plus important : **écrire un maximum de code**. La théorie ne s'ancre qu'en pratiquant.

---

## Ce que tu vas apprendre

À la fin de ce cours, tu seras capable de :

- Comprendre comment fonctionne le web (client, serveur, HTTP)
- Structurer une page avec HTML sémantique
- Styliser avec CSS moderne (variables, flexbox, responsive)
- Organiser un projet web proprement
- Versionner ton code avec Git
- Mettre en ligne un site statique

---

## Plan du cours

Suis les fiches dans cet ordre :

| #   | Fiche                                          | Contenu                                                 |
| --- | ---------------------------------------------- | ------------------------------------------------------- |
| 1   | [fonctionnement-web](/fonctionnement-web/)     | Comment fonctionne le web : client/serveur, HTTP, URLs  |
| 2   | [chemins](/chemins/)                           | Chemins relatifs/absolus, arborescence de fichiers      |
| 3   | [organiser](/organiser/)                       | Structure d'un projet web                               |
| 4   | [htmlcss](/htmlcss/)                           | Bases du HTML et CSS                                    |
| 5   | [css/variables](/css/variables/)               | Variables CSS (custom properties)                       |
| 6   | [css/organiser](/css/organiser/)               | Découper son CSS en plusieurs fichiers                  |
| 7   | [css/responsive](/css/responsive/)             | Responsive design : media queries et approches modernes |
| 8   | [git](/git/)                                   | Contrôle de version avec Git                            |

---

## Pourquoi apprendre "à la main" en 2025 ?

Les IA génératives (ChatGPT, Claude, Copilot…) peuvent produire du code HTML/CSS fonctionnel en quelques secondes. Alors pourquoi passer des heures à l'écrire soi-même ?

### Ce que l'IA ne peut pas faire à ta place

1. **Comprendre ce que tu construis.** L'IA génère du code, mais c'est toi qui dois savoir _pourquoi_ ce code fonctionne — ou ne fonctionne pas. Sans cette compréhension, tu ne peux ni débugger, ni adapter, ni faire évoluer.

2. **Poser les bonnes questions.** Un prompt efficace suppose que tu saches déjà ce que tu cherches. "Fais-moi un bouton" donne un résultat générique. Savoir demander "un bouton accessible avec état focus visible et transition douce" suppose que tu connaisses ces concepts.

3. **Juger la qualité.** L'IA produit du code qui "marche". Mais est-il accessible ? Maintenable ? Performant ? Sémantiquement correct ? Sans bases solides, tu ne peux pas évaluer ce qu'elle te donne.

4. **Prendre la responsabilité.** Le code que tu livres, c'est _ton_ code. "L'IA l'a généré" n'est pas une excuse acceptable face à un bug en production ou un problème d'accessibilité.

### Le vrai risque

Ce n'est pas que l'IA "vole" le travail des juniors. C'est la **dépendance sans compréhension** : produire du code qu'on ne maîtrise pas, accumuler de la dette technique invisible, être bloqué dès que l'IA ne comprend pas le contexte.

Un développeur qui maîtrise les fondamentaux _et_ sait utiliser l'IA sera toujours plus efficace qu'un développeur qui dépend uniquement de l'un ou de l'autre.

---

## Comment utiliser l'IA pendant ce cours

L'IA n'est pas interdite. Mais elle doit rester un **outil d'apprentissage**, pas un distributeur de réponses.
Si vous utlisez des agends dans vos étiteur, comme Claude-code, Codex, Antigravity il est fortement conseiller d'ajouter le suivant [AGENT.md](https://gist.github.com/1cg/a6c6f2276a1fe5ee172282580a44a7ac)

### La règle : chercher d'abord, IA ensuite

Avant de prompter :

1. **Cherche sur MDN** (documentation de référence)
2. **Lis le message d'erreur** (vraiment, en entier)
3. **Inspecte ton code** avec les DevTools du navigateur
4. **Formule précisément ton problème** — souvent, ça suffit à trouver la solution

Si tu es toujours bloqué après 15-20 minutes : utilise l'IA comme un **tuteur**, pas comme un générateur de code.

### Exemples de prompts

**❌ Passif — tu n'apprends rien :**

> "Comment faire un bouton en HTML ?"

**✅ Actif — tu apprends :**

> "Je veux créer un bouton cliquable en HTML. Ne me donne pas le code directement. Explique-moi d'abord quelle balise utiliser et pourquoi, puis guide-moi pour que je l'écrive moi-même."

---

**❌ Passif :**

> "Mon CSS ne marche pas, corrige-le."

**✅ Actif :**

> "Mon CSS ne s'applique pas. Quelles sont les causes courantes ? Pose-moi des questions pour que je trouve moi-même le problème."

---

**❌ Passif :**

> "Crée-moi une page web complète."

**✅ Actif :**

> "Je veux structurer une page avec header, main et footer. Explique-moi la structure HTML sémantique appropriée et pourquoi. Je l'écrirai ensuite moi-même."

---

## Construis ta propre documentation

Au fil du cours, note ce que tu apprends dans un format qui te convient :

- Fichier Markdown
- Carnet papier
- Obsidian, Notion, ou autre

Ce qui compte : **reformuler avec tes mots**. Copier-coller n'ancre rien. Expliquer comme si tu enseignais à quelqu'un, oui.

---

## Ressources

### Documentation officielle

- [MDN Web Docs](https://developer.mozilla.org/fr/) — La référence pour HTML, CSS, JavaScript
- [W3C](https://www.w3.org/) — Les standards du web

### Communautés

- [StackOverflow](https://stackoverflow.com/) — Questions/réponses (cherche avant de poster)
- [Dev.to](https://dev.to/) — Articles de la communauté

### Pour aller plus loin

- [freeCodeCamp](https://www.freecodecamp.org/) — Exercices interactifs gratuits
- [CSS Tricks](https://css-tricks.com/) — Techniques CSS avancées
- [web.dev](https://web.dev/) — Bonnes pratiques modernes (Google)
