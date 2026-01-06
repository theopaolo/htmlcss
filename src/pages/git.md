---
layout: ../layouts/MarkdownLayout.astro
title: Git - Controle de version
---

# Git — Contrôle de version

## Qu'est-ce que Git ?

Git est un logiciel de **contrôle de version** développé par Linus Torvalds, le créateur du noyau Linux. Il permet de collaborer à plusieurs sur du code.

## Pourquoi Git ?

Imagine que tu travailles sur un projet et que tu veuilles :

- **Revenir en arrière** après avoir cassé quelque chose
- **Tester une idée** sans risquer le code qui fonctionne
- **Collaborer** avec d'autres sans écraser leur travail
- **Garder une trace** de ce qui a été fait, quand, et pourquoi

Git résout ces problèmes. C'est un logiciel qui enregistre l'historique de ton projet, comme une machine à remonter le temps pour ton code.

---

## Git ≠ GitHub

| Git                                  | GitHub                                  |
| ------------------------------------ | --------------------------------------- |
| Logiciel installé sur ton ordinateur | Service web qui héberge des projets Git |
| Fonctionne hors ligne                | Nécessite internet                      |
| Gratuit et open source               | Gratuit avec options payantes           |

Git peut être installé sur vos propres serveurs. Il existe d'autres hébergeurs Git :

- [GitHub](https://github.com) (le plus populaire)
- [GitLab](https://gitlab.com)
- [Gitea](https://gitea.io) (auto-hébergeable)
- [Codeberg](https://codeberg.org) (open source, gratuit)

---

## Le modèle mental de Git

Git fonctionne comme un **système de photos** de ton projet :

```
[Ton code actuel] → [Zone de préparation] → [Album photo] → [Copie en ligne]
     (working)          (staging)            (commits)        (remote)
```

### Pourquoi une "zone de préparation" (staging) ?

Tu ne veux pas toujours photographier _tout_ ce qui a changé. Parfois tu as modifié 5 fichiers mais tu veux n'en commiter que 2 (parce qu'ils concernent la même fonctionnalité). Le staging te permet de **choisir** ce qui sera dans la prochaine photo.

### Qu'est-ce qu'un commit ?

Un commit = une **photo datée** de ton projet avec un message qui explique ce qui a changé. L'ensemble des commits forme l'historique du projet.

---

## Installation et configuration

### Installer Git

Suis la documentation officielle : [git-scm.com/install](https://git-scm.com/install/)

### Configuration initiale (une seule fois)

```bash
git config --global user.name "Ton Nom"
git config --global user.email "ton.email@example.com"
```

Cette identité sera attachée à chaque commit que tu feras.

**Vérifier ta configuration :**

```bash
git config --list
```

---

## Les 4 commandes essentielles

Pour 90% de ton travail quotidien, tu n'as besoin que de ces commandes :

### 1. Voir l'état du projet

```bash
git status
```

Cette commande te dit :

- Quels fichiers ont été modifiés
- Quels fichiers sont prêts à être commités (staged)
- Quels fichiers ne sont pas suivis par Git

**Utilise `git status` souvent.** C'est ta boussole.

### 2. Préparer des fichiers (staging)

```bash
git add index.html          # Ajoute un fichier spécifique
git add css/                # Ajoute tout un dossier
git add .                   # Ajoute tout ce qui a changé
```

### 3. Créer un commit (prendre la photo)

```bash
git commit -m "Ajoute la page d'accueil"
```

Le message entre guillemets décrit ce que tu as fait. C'est important — tu te remercieras dans 6 mois.

### 4. Envoyer vers GitHub

```bash
git push
```

Synchronise tes commits locaux avec le serveur distant.

---

## Workflow complet : ton premier projet

### Étape 1 : Créer le projet

```bash
mkdir mon-site
cd mon-site
git init
```

`git init` crée un dossier caché `.git/` qui contient tout l'historique.

### Étape 2 : Créer le .gitignore (AVANT tout commit)

```bash
touch .gitignore
```

Contenu du fichier :

```
# Dépendances (ne jamais commiter)
node_modules/

# Fichiers système
.DS_Store
Thumbs.db

# Fichiers sensibles
.env
```

### Étape 3 : Créer tes fichiers

```bash
echo "# Mon Site" > README.md
touch index.html
```

### Étape 4 : Premier commit

```bash
git status              # Vérifie ce qui sera ajouté
git add .               # Prépare tout
git commit -m "Premier commit - structure initiale"
```

### Étape 5 : Lier à GitHub (une seule fois par projet)

1. Crée un nouveau repo sur github.com
2. GitHub te donne des commandes à copier :

```bash
git remote add origin https://github.com/ton-nom/mon-site.git
git branch -M main
git push -u origin main
```

### Étape 6 : Workflow quotidien

```bash
# Tu modifies tes fichiers...
git status                              # Qu'est-ce qui a changé ?
git add .                               # Prépare les changements
git commit -m "Ajoute le formulaire de contact"
git push                                # Envoie sur GitHub
```

---

## Le .gitignore — Règles essentielles

### Pourquoi c'est critique ?

GitHub n'est pas un disque dur en ligne. C'est un hébergeur de **code source**. Si tu commits des fichiers lourds ou générés automatiquement :

- Ton repo devient lent à cloner
- Tu peux atteindre les limites de stockage
- Tu exposes potentiellement des données sensibles

### Ce qu'il faut TOUJOURS ignorer

| Fichier/Dossier   | Pourquoi l'ignorer                                |
| ----------------- | ------------------------------------------------- |
| `node_modules/`   | Régénérable avec `npm install`, peut peser 500Mo+ |
| `.env`            | Contient des mots de passe et clés secrètes       |
| `dist/`, `build/` | Fichiers générés automatiquement                  |
| `.DS_Store`       | Fichier système Mac, inutile                      |
| `*.mp4`, `*.psd`  | Fichiers lourds, pas du code                      |

### Exemple de .gitignore pour un projet web

```
# Dépendances
node_modules/
vendor/

# Environnement
.env
.env.local
.env.*.local

# Build
dist/
build/
*.log

# Système
.DS_Store
Thumbs.db
*.swp
*~

# IDE
.vscode/
.idea/
```

**Générateur automatique :** [gitignore.io](https://gitignore.io)

---

## Messages de commit

### Ce qui fait un bon message

Un message de commit doit répondre à : **"Qu'est-ce que ce commit fait ?"**

✅ **Bon :**

```bash
git commit -m "Ajoute la validation du formulaire de contact"
git commit -m "Corrige le bug d'affichage du menu sur mobile"
git commit -m "Supprime les styles inutilisés"
```

❌ **Mauvais :**

```bash
git commit -m "update"
git commit -m "fix"
git commit -m "wip"
git commit -m "azertyuiop"
```

### Format recommandé

Commence par un **verbe à l'impératif** :

- Ajoute, Corrige, Supprime, Améliore, Refactorise, Met à jour

---

## Erreurs courantes et solutions

### "J'ai oublié le .gitignore et j'ai commité node_modules"

```bash
# 1. Ajoute node_modules au .gitignore
echo "node_modules/" >> .gitignore

# 2. Retire node_modules du suivi Git (sans supprimer les fichiers)
git rm -r --cached node_modules/

# 3. Commit le changement
git commit -m "Retire node_modules du suivi Git"
git push
```

### "J'ai fait git add par erreur"

```bash
git reset HEAD fichier.txt    # Retire un fichier du staging
git reset HEAD                # Retire tout du staging
```

### "Je veux annuler mes modifications non commitées"

```bash
git checkout -- fichier.txt   # Annule les modifs d'un fichier
git checkout -- .             # Annule tout (ATTENTION: irréversible)
```

### "Je veux voir ce qui a changé"

```bash
git diff                      # Différences non stagées
git diff --staged             # Différences stagées
git log --oneline             # Historique condensé
```

---

## Git dans VS Code

VS Code intègre Git visuellement :

1. **Icône Source Control** (Ctrl+Shift+G) — voir les changements
2. **+** à côté d'un fichier — équivalent de `git add`
3. **Message + ✓** — équivalent de `git commit`
4. **... → Push** — équivalent de `git push`

Apprends d'abord les commandes en terminal. Utilise ensuite l'interface VS Code pour gagner du temps.

---

## Ressources

- [Git - Documentation officielle (FR)](https://git-scm.com/book/fr/v2)
- [Oh Shit, Git!?!](https://ohshitgit.com/fr) — solutions aux erreurs courantes
- [Visualizing Git](https://git-school.github.io/visualizing-git/) — comprendre Git visuellement

---

## Exercice pratique

1. Crée un dossier `exercice-git/`
2. Initialise Git avec `git init`
3. Crée un `.gitignore` qui ignore `node_modules/` et `.env`
4. Crée un `index.html` avec une structure HTML minimale
5. Fais ton premier commit avec un message clair
6. Crée un repo sur GitHub et pousse ton code
7. Modifie `index.html`, puis fais un second commit et push

**Bonus :** Utilise `git log --oneline` pour voir ton historique.
