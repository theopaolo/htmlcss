---
layout: ../layouts/MarkdownLayout.astro
title: Comment fonctionne le web
---

# Comment fonctionne le web

Avant d'écrire du code, il est utile de comprendre _où_ ce code s'exécute et _comment_ il arrive jusqu'à l'écran de l'utilisateur.

---

## Un peu d'histoire

### 1989 — La naissance du Web

Le World Wide Web a été inventé par **Tim Berners-Lee**, un chercheur au CERN (laboratoire européen de physique des particules en Suisse). Son objectif : permettre aux scientifiques de partager des documents liés entre eux, accessibles depuis n'importe quel ordinateur.

Pour cela, il a créé trois technologies fondamentales :

| Technologie | Rôle                                            |
| ----------- | ----------------------------------------------- |
| **HTML**    | Langage pour structurer les documents           |
| **URL**     | Système d'adresses pour localiser les documents |
| **HTTP**    | Protocole pour transférer les documents         |

Le premier site web a été mis en ligne le **6 août 1991**. Il expliquait simplement ce qu'était le World Wide Web.

### 1993-1995 — L'explosion

- **1993** : Mosaic, le premier navigateur grand public, rend le web accessible à tous
- **1994** : Naissance de Netscape Navigator
- **1995** : Internet Explorer, JavaScript, et le début des "guerres des navigateurs"

### Aujourd'hui

Le web est devenu la plateforme universelle. Les mêmes technologies de base (HTML, CSS, JavaScript) permettent de créer des sites vitrines, des applications complexes, des jeux, des outils professionnels.

---

## Le modèle Client-Serveur

Le web fonctionne sur un principe simple : une machine **demande**, une autre **répond**.

### Définitions

**Client**
: La machine de l'utilisateur — ordinateur, téléphone, tablette. Plus précisément, c'est le _navigateur_ (Firefox, Chrome, Safari) qui joue le rôle de client.

**Serveur**
: Un ordinateur distant, souvent dans un data center, qui stocke les fichiers du site web et les envoie sur demande.

### Le dialogue Client-Serveur

```
┌─────────────────┐                      ┌─────────────────┐
│     CLIENT      │                      │     SERVEUR     │
│   (Navigateur)  │                      │   (Data center) │
│                 │                      │                 │
│  1. Tu tapes    │   ── Requête HTTP ─> │  2. Le serveur  │
│     une URL     │                      │     reçoit la   │
│                 │                      │     demande     │
│                 │                      │                 │
│  4. Le          │ <─ Réponse HTTP ──── │  3. Il envoie   │
│     navigateur  │    (HTML/CSS/JS)     │     les fichiers│
│     affiche     │                      │                 │
│     la page     │                      │                 │
└─────────────────┘                      └─────────────────┘
```

### Exemple concret

1. Tu ouvres ton navigateur et tapes `wikipedia.org`
2. Ton navigateur envoie une **requête HTTP** aux serveurs de Wikipédia : "Donne-moi la page d'accueil"
3. Le serveur de Wikipédia reçoit cette requête et prépare une **réponse** : le code HTML de la page, les fichiers CSS, les images
4. Ton navigateur reçoit ces fichiers et les **interprète** pour afficher la page à l'écran

Ce processus prend généralement quelques centaines de millisecondes.

---

## Qu'est-ce qu'une URL ?

**URL** signifie _Uniform Resource Locator_ — c'est l'adresse d'une ressource sur le web.

### Anatomie d'une URL

```
https://www.exemple.com:443/dossier/page.html?id=123#section2
└──┬──┘ └───────┬───────┘└─┬┘└───────┬───────┘└───┬───┘└───┬───┘
protocole    domaine    port    chemin       requête   ancre
```

| Partie        | Exemple              | Rôle                                        |
| ------------- | -------------------- | ------------------------------------------- |
| **Protocole** | `https://`           | Comment communiquer (HTTP sécurisé)         |
| **Domaine**   | `www.exemple.com`    | Quelle machine contacter                    |
| **Port**      | `:443`               | Quelle "porte" utiliser (souvent implicite) |
| **Chemin**    | `/dossier/page.html` | Quel fichier demander                       |
| **Requête**   | `?id=123`            | Paramètres supplémentaires                  |
| **Ancre**     | `#section2`          | Position dans la page                       |

### Le système DNS

Quand tu tapes `wikipedia.org`, ton ordinateur ne sait pas où se trouve le serveur de Wikipédia. Il doit d'abord demander à un **serveur DNS** (Domain Name System) qui traduit le nom de domaine en adresse IP :

```
wikipedia.org  →  DNS  →  208.80.154.224
```

C'est comme un annuaire téléphonique : tu cherches un nom, tu obtiens un numéro.

---

## Le protocole HTTP

**HTTP** signifie _HyperText Transfer Protocol_. C'est le langage que parlent les clients et les serveurs pour s'échanger des informations.

### Les méthodes HTTP

Quand le client envoie une requête, il précise ce qu'il veut faire :

| Méthode    | Signification                 | Exemple               |
| ---------- | ----------------------------- | --------------------- |
| **GET**    | "Donne-moi cette ressource"   | Afficher une page     |
| **POST**   | "Voici des données à traiter" | Envoyer un formulaire |
| **PUT**    | "Remplace cette ressource"    | Modifier un profil    |
| **DELETE** | "Supprime cette ressource"    | Supprimer un compte   |

Pour l'instant, tu utiliseras surtout **GET** (navigation) et **POST** (formulaires).

### Les codes de réponse

Le serveur répond avec un **code de statut** qui indique si tout s'est bien passé :

| Code    | Signification          | Tu l'as vu ?                            |
| ------- | ---------------------- | --------------------------------------- |
| **200** | OK, tout va bien       | ✓ (invisible, mais c'est le cas normal) |
| **301** | Redirection permanente | Quand un site a changé d'adresse        |
| **404** | Page non trouvée       | La fameuse "erreur 404"                 |
| **500** | Erreur serveur         | Le serveur a planté                     |

---

## Côté client vs côté serveur

### Code côté client (front-end)

Le code **côté client** s'exécute dans le navigateur de l'utilisateur :

- **HTML** : Structure le contenu
- **CSS** : Définit l'apparence
- **JavaScript** : Ajoute de l'interactivité

Ce code est **visible** par l'utilisateur (clic droit → "Afficher le code source").

### Code côté serveur (back-end)

Le code **côté serveur** s'exécute sur le serveur, avant d'envoyer la réponse :

- **PHP**, **Python**, **Ruby**, **Node.js**, **Java**...
- Accède aux bases de données
- Gère l'authentification
- Génère du HTML dynamiquement

Ce code est **invisible** pour l'utilisateur — il ne voit que le résultat (le HTML généré).

### Exemple : une page de profil

1. Tu cliques sur "Mon profil" la page `profil.php` est appelée requête GET envoyée au serveur
2. Le serveur exécute du code PHP/Python qui :
   - Vérifie que tu es connecté
   - Récupère tes informations dans la base de données
   - Génère une page HTML avec tes données
3. Le serveur envoie ce HTML au navigateur
4. Le navigateur affiche la page avec ton nom, ta photo, etc.

Le HTML que tu vois dans le navigateur a été **généré** par le serveur — ce n'est pas un fichier statique.

---

## Sites statiques vs sites dynamiques

### Site statique

- Les fichiers HTML/CSS/JS sont stockés tels quels sur le serveur
- Le serveur envoie exactement ce qui est stocké
- Le contenu est le même pour tout le monde
- Exemples : portfolio, documentation, blog simple

### Site dynamique

- Le serveur génère le HTML à chaque requête
- Le contenu peut changer selon l'utilisateur, l'heure, les données
- Nécessite un langage back-end et souvent une base de données
- Exemples : réseaux sociaux, e-commerce, applications web

**Dans ce cours**, tu crées des sites statiques. C'est la base, et c'est suffisant pour beaucoup de projets.

---

## Les outils du développeur

Ton navigateur intègre des outils puissants pour comprendre ce qui se passe.

### Ouvrir les DevTools

- **Chrome/Edge** : F12 ou Ctrl+Shift+I (Cmd+Option+I sur Mac)
- **Firefox** : F12 ou Ctrl+Shift+I
- **Safari** : Activer dans Préférences → Avancé, puis Cmd+Option+I

### Onglets utiles

| Onglet       | Ce qu'il montre                                               |
| ------------ | ------------------------------------------------------------- |
| **Elements** | Le HTML et CSS de la page (modifiable en direct)              |
| **Console**  | Les messages JavaScript et les erreurs                        |
| **Network**  | Toutes les requêtes HTTP (fichiers chargés, temps de réponse) |
| **Sources**  | Les fichiers originaux du site                                |

### Exercice : observer une requête

1. Ouvre les DevTools (F12)
2. Va dans l'onglet **Network**
3. Rafraîchis la page (F5)
4. Tu vois toutes les requêtes : le HTML, puis les CSS, les images, les scripts...
5. Clique sur une requête pour voir les détails (headers, réponse, temps)

---

## Récapitulatif

| Concept       | Définition                                                |
| ------------- | --------------------------------------------------------- |
| **Client**    | Le navigateur qui demande des ressources                  |
| **Serveur**   | L'ordinateur qui stocke et envoie les ressources          |
| **HTTP**      | Le protocole de communication entre client et serveur     |
| **URL**       | L'adresse d'une ressource sur le web                      |
| **DNS**       | Le système qui traduit les noms de domaine en adresses IP |
| **Front-end** | Code exécuté côté client (HTML, CSS, JS)                  |
| **Back-end**  | Code exécuté côté serveur (PHP, Python, etc.)             |

---

## Pour aller plus loin

- [Comment fonctionne Internet ? (MDN)](https://developer.mozilla.org/fr/docs/Learn/Common_questions/How_does_the_Internet_work)
- [Histoire du Web (W3C)](https://www.w3.org/History.html)
- [Le premier site web (reconstitution)](http://info.cern.ch/hypertext/WWW/TheProject.html)
