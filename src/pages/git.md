---
layout: ../layouts/MarkdownLayout.astro
title: Git — Contrôle de version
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

## Les commandes essentielles

### Voir l'état du projet

```bash
git status
```

Cette commande te dit :

- Quels fichiers ont été modifiés
- Quels fichiers sont prêts à être commités (staged)
- Quels fichiers ne sont pas suivis par Git

**Utilise `git status` souvent.** C'est ta boussole.

### Préparer des fichiers (staging)

```bash
git add index.html          # Ajoute un fichier spécifique
git add css/                # Ajoute tout un dossier
git add .                   # Ajoute tout ce qui a changé
```

### Créer un commit (prendre la photo)

```bash
git commit -m "Ajoute la page d'accueil"
```

Le message entre guillemets décrit ce que tu as fait. C'est important — tu te remercieras dans 6 mois.

### Envoyer vers GitHub

```bash
git push
```

Synchronise tes commits locaux avec le serveur distant.

### Récupérer les modifications depuis GitHub

```bash
git pull
```

Récupère les commits faits par d'autres (ou par toi depuis une autre machine).

---

## Deux façons de démarrer un projet

### Option 1 : Créer un nouveau projet (git init)

```bash
mkdir mon-site
cd mon-site
git init
```

`git init` crée un dossier caché `.git/` qui contient tout l'historique.

### Option 2 : Récupérer un projet existant (git clone)

```bash
git clone https://github.com/utilisateur/projet.git
```

Cette commande :

1. Crée un dossier `projet/`
2. Télécharge tout l'historique Git
3. Configure automatiquement le lien vers GitHub

**Exemple concret :**

```bash
# Cloner un repo
git clone https://github.com/facebook/react.git

# Entrer dans le dossier
cd react

# Tu as maintenant tout le code et tout l'historique
git log --oneline
```

**Cloner dans un dossier avec un nom différent :**

```bash
git clone https://github.com/utilisateur/projet.git mon-dossier
```

---

## Les branches

### Qu'est-ce qu'une branche ?

Une branche est une **ligne de développement parallèle**. Par défaut, tu travailles sur la branche `main`.

```
        A---B---C  (feature)
       /
  D---E---F---G  (main)
```

Les branches permettent de :

- Développer une fonctionnalité sans casser le code principal
- Tester des idées en toute sécurité
- Collaborer à plusieurs sur différentes parties du projet

### Voir les branches

```bash
git branch              # Liste les branches locales
git branch -a           # Liste toutes les branches (locales + distantes)
```

La branche active est marquée d'un `*`.

### Créer une branche

```bash
git branch ma-feature
```

Crée une branche mais ne change pas de branche.

### Changer de branche

**Méthode moderne (Git 2.23+) :**

```bash
git switch ma-feature           # Passer à une branche existante
git switch -c nouvelle-feature  # Créer ET passer à une nouvelle branche
```

**Méthode classique :**

```bash
git checkout ma-feature           # Passer à une branche existante
git checkout -b nouvelle-feature  # Créer ET passer à une nouvelle branche
```

`git switch` est plus clair car il fait une seule chose. `git checkout` est plus ancien et a plusieurs usages (ce qui peut prêter à confusion).

### Workflow de branche typique

```bash
# 1. Créer et passer sur une nouvelle branche
git switch -c feature/formulaire-contact

# 2. Travailler, commiter...
git add .
git commit -m "Ajoute le formulaire de contact"

# 3. Pousser la branche sur GitHub
git push -u origin feature/formulaire-contact

# 4. Revenir sur main
git switch main

# 5. Fusionner la feature (ou faire une Pull Request sur GitHub)
git merge feature/formulaire-contact

# 6. Supprimer la branche devenue inutile
git branch -d feature/formulaire-contact
```

### Nommer ses branches

Conventions courantes :

| Préfixe     | Usage                   | Exemple                  |
| ----------- | ----------------------- | ------------------------ |
| `feature/`  | Nouvelle fonctionnalité | `feature/dark-mode`      |
| `fix/`      | Correction de bug       | `fix/menu-mobile`        |
| `refactor/` | Refactorisation         | `refactor/css-variables` |

---

## Les remotes (dépôts distants)

### Qu'est-ce qu'un remote ?

Un **remote** est un dépôt Git hébergé sur un serveur (GitHub, GitLab, etc.). C'est la copie "en ligne" de ton projet.

Par convention, le remote principal s'appelle `origin`.

### Voir les remotes configurés

```bash
git remote              # Liste les noms des remotes
git remote -v           # Liste avec les URLs (fetch et push)
```

Exemple de sortie :

```
origin  https://github.com/ton-nom/mon-projet.git (fetch)
origin  https://github.com/ton-nom/mon-projet.git (push)
```

### Connecter un repo local à un remote existant

Si tu as créé ton projet avec `git init` et que tu veux le lier à un repo GitHub :

```bash
# Ajouter un remote nommé "origin"
git remote add origin https://github.com/ton-nom/mon-projet.git

# Vérifier que c'est bien configuré
git remote -v

# Premier push (avec -u pour configurer le tracking)
git push -u origin main
```

Le flag `-u` (ou `--set-upstream`) lie ta branche locale `main` à la branche distante `origin/main`. Après ça, tu peux simplement faire `git push` sans préciser le remote.

### Changer l'URL d'un remote

Si tu as fait une faute de frappe ou si le repo a été déplacé :

```bash
git remote set-url origin https://github.com/nouveau-nom/nouveau-projet.git
```

### Renommer un remote

```bash
git remote rename origin ancien-origin
```

### Supprimer un remote

```bash
git remote remove origin
```

---

## Travailler avec plusieurs remotes

### Pourquoi plusieurs remotes ?

Cas courants :

- **Fork** : Tu contribues à un projet open source — tu as ton fork (`origin`) et le projet original (`upstream`)
- **Déploiement** : Un remote pour le code (`origin`), un autre pour la production (`production`)
- **Backup** : Ton code sur GitHub (`origin`) et une copie sur GitLab (`gitlab`)

### Ajouter un second remote

```bash
# Ajouter le repo original d'un projet forké
git remote add upstream https://github.com/auteur-original/projet.git

# Vérifier
git remote -v
```

Sortie :

```
origin    https://github.com/ton-nom/projet.git (fetch)
origin    https://github.com/ton-nom/projet.git (push)
upstream  https://github.com/auteur-original/projet.git (fetch)
upstream  https://github.com/auteur-original/projet.git (push)
```

### Push/Pull vers un remote spécifique

```bash
# Push vers origin (par défaut)
git push origin main

# Push vers un autre remote
git push gitlab main

# Pull depuis upstream
git pull upstream main
```

### Workflow fork typique (contribution open source)

```bash
# 1. Cloner ton fork
git clone https://github.com/ton-nom/projet-forke.git
cd projet-forke

# 2. Ajouter le repo original comme "upstream"
git remote add upstream https://github.com/auteur-original/projet.git

# 3. Créer une branche pour ta contribution
git switch -c feature/ma-contribution

# 4. Travailler, commiter...
git add .
git commit -m "Ajoute une nouvelle fonctionnalité"

# 5. Pousser vers TON fork
git push origin feature/ma-contribution

# 6. Créer une Pull Request sur GitHub (interface web)

# 7. Plus tard, synchroniser avec l'original
git switch main
git pull upstream main
git push origin main
```

### Récapitulatif des commandes remote

| Commande                               | Action                            |
| -------------------------------------- | --------------------------------- |
| `git remote`                           | Lister les remotes                |
| `git remote -v`                        | Lister avec les URLs              |
| `git remote add <nom> <url>`           | Ajouter un remote                 |
| `git remote remove <nom>`              | Supprimer un remote               |
| `git remote rename <ancien> <nouveau>` | Renommer un remote                |
| `git remote set-url <nom> <url>`       | Changer l'URL d'un remote         |
| `git push <remote> <branche>`          | Pousser vers un remote spécifique |
| `git pull <remote> <branche>`          | Tirer depuis un remote spécifique |

---

## Workflow complet : nouveau projet

### Étape 1 : Créer le projet

```bash
mkdir mon-site
cd mon-site
git init
```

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

Ou avec la syntaxe moderne :

```bash
git restore fichier.txt       # Annule les modifs d'un fichier
git restore .                 # Annule tout
```

### "Je veux voir ce qui a changé"

```bash
git diff                      # Différences non stagées
git diff --staged             # Différences stagées
git log --oneline             # Historique condensé
git log --oneline --graph     # Historique avec visualisation des branches
```

### "Je suis sur la mauvaise branche"

```bash
# Si tu n'as pas encore commité
git stash                     # Met de côté tes modifications
git switch bonne-branche      # Change de branche
git stash pop                 # Récupère tes modifications

# Si tu as déjà commité sur la mauvaise branche
# (plus avancé, cherche "git cherry-pick" ou "git rebase")
```

---

## Récapitulatif des commandes

| Commande                      | Action                              |
| ----------------------------- | ----------------------------------- |
| `git init`                    | Initialiser un nouveau repo         |
| `git clone <url>`             | Cloner un repo existant             |
| `git status`                  | Voir l'état des fichiers            |
| `git add <fichier>`           | Ajouter au staging                  |
| `git commit -m "message"`     | Créer un commit                     |
| `git push`                    | Envoyer vers le serveur distant     |
| `git pull`                    | Récupérer depuis le serveur distant |
| `git branch`                  | Lister les branches                 |
| `git switch <branche>`        | Changer de branche                  |
| `git switch -c <branche>`     | Créer et changer de branche         |
| `git merge <branche>`         | Fusionner une branche               |
| `git log --oneline`           | Voir l'historique                   |
| `git diff`                    | Voir les modifications              |
| `git restore <fichier>`       | Annuler les modifications           |
| `git remote -v`               | Voir les remotes configurés         |
| `git remote add <nom> <url>`  | Ajouter un remote                   |
| `git push <remote> <branche>` | Pousser vers un remote spécifique   |

---

## Git dans VS Code

VS Code intègre Git visuellement :

1. **Icône Source Control** (Ctrl+Shift+G) — voir les changements
2. **+** à côté d'un fichier — équivalent de `git add`
3. **Message + ✓** — équivalent de `git commit`
4. **... → Push** — équivalent de `git push`
5. **Barre inférieure** — affiche la branche actuelle, clic pour changer

Apprends d'abord les commandes en terminal. Utilise ensuite l'interface VS Code pour gagner du temps.

---

## Ressources

- [Git - Documentation officielle (FR)](https://git-scm.com/book/fr/v2)
- [Oh Shit, Git!?!](https://ohshitgit.com/fr) — solutions aux erreurs courantes
- [Visualizing Git](https://git-school.github.io/visualizing-git/) — comprendre Git visuellement
- [Learn Git Branching](https://learngitbranching.js.org/?locale=fr_FR) — tutoriel interactif sur les branches

---

## Exercice pratique

### Partie 1 : Créer un projet

1. Crée un dossier `exercice-git/`
2. Initialise Git avec `git init`
3. Crée un `.gitignore` qui ignore `node_modules/` et `.env`
4. Crée un `index.html` avec une structure HTML minimale
5. Fais ton premier commit avec un message clair
6. Crée un repo sur GitHub et pousse ton code

### Partie 2 : Travailler avec les branches

7. Crée une branche `feature/style` avec `git switch -c feature/style`
8. Crée un fichier `style.css` et lie-le à ton HTML
9. Commit tes changements
10. Reviens sur `main` avec `git switch main`
11. Vérifie que `style.css` n'existe pas sur `main`
12. Fusionne la branche : `git merge feature/style`
13. Vérifie que `style.css` est maintenant sur `main`
14. Pousse tout sur GitHub

### Partie 3 : Cloner un projet

15. Va sur GitHub et choisis un repo public (ex: un template HTML)
16. Clone-le avec `git clone <url>`
17. Explore l'historique avec `git log --oneline`

### Partie 4 : Manipuler les remotes

18. Dans ton projet `exercice-git/`, vérifie les remotes avec `git remote -v`
19. Ajoute un second remote (peut être fictif) : `git remote add backup https://github.com/ton-nom/backup.git`
20. Vérifie avec `git remote -v` — tu dois voir `origin` et `backup`
21. Supprime le remote backup : `git remote remove backup`

**Bonus :** Utilise `git log --oneline --graph --all` pour visualiser les branches.
