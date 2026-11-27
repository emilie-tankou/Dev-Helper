# 💡 DevHelper — le compagnon de formation en développement web

> Un mémo personnalisable des commandes Git, HTML/CSS et JavaScript, avec une checklist pour suivre ses projets. Tout est sauvegardé dans le navigateur, sans compte ni serveur.

🔗 **Démo en ligne** : [dev-helper-coral.vercel.app](https://dev-helper-coral.vercel.app)

## Aperçu

![Accueil](docs/screenshots/accueil2.png)
![formulaire mémo](docs/screenshots/memoform.png)

<!-- Vidéo de démonstration : en modifiant ce fichier sur github.com, glissez le fichier .mp4 à cet endroit ; GitHub insère lui-même le lien. -->

## Tester la démo

1. Ouvrez la démo et allez dans le mémo Git.
2. Tapez « branch » dans la recherche, puis copiez une commande en un clic.
3. Ajoutez une commande personnalisée, puis passez en mode clair.
4. Créez un groupe dans la checklist et cochez des étapes : tout reste enregistré dans votre navigateur.

## Problématique

Pendant la formation, on perd du temps à rechercher en boucle les mêmes commandes et syntaxes. Il n'existe pas d'outil centralisé, personnalisable et pensé pour un élève en formation.

## Solution

DevHelper propose un **mémo prêt à l'emploi**, que chacun enrichit avec ses propres commandes au fil de sa formation. Chaque commande se copie en un clic, et la recherche filtre les résultats en temps réel.

## Fonctionnalités

- 🌿 **Mémo Git** : démarrer, enregistrer, branches, dépôt distant, annuler et corriger
- 🎨 **Mémo HTML & CSS** : structure d'une page, balises sémantiques, formulaires, sélecteurs, Flexbox, Grid, variables, responsive, animations
- ⚡ **Mémo JavaScript** : variables, fonctions, tableaux, objets, chaînes, DOM, `fetch` et asynchrone, stockage du navigateur, modules
- ➕ **Commandes personnalisées** : ajout et suppression, rangées dans la catégorie de votre choix
- ✅ **Checklist projet** : créez vos propres groupes d'étapes, cochez-les et suivez votre progression
- 🔍 **Recherche instantanée** dans chaque section (commande et description)
- 📋 **Copie en un clic** de chaque commande
- 🌙 **Mode sombre / clair**, mémorisé d'une visite à l'autre
- 📱 **Interface adaptée au mobile** (menu latéral repliable)
- Plus de **170 mémos** de base, comptés automatiquement sur la page d'accueil avec vos commandes personnalisées

## Stack

[React 18](https://react.dev) + [Vite](https://vitejs.dev) · [React Router v6](https://reactrouter.com) · CSS (variables, Flexbox, Grid) · `localStorage` pour la persistance · hébergement Vercel

## Pages

| Route | Page |
|---|---|
| `/` | Accueil : accès rapide et compteurs |
| `/git` | Mémo Git |
| `/html-css` | Mémo HTML & CSS |
| `/js` | Mémo JavaScript |
| `/checklist` | Checklist projet |
| `*` | Page 404 |

## Structure du projet

```
Dev-Helper/
├── public/                  icônes
├── src/
│   ├── components/          composants réutilisables
│   │   ├── NavBar.jsx
│   │   ├── MemoPage.jsx     page de mémo générique (recherche, ajout, suppression)
│   │   ├── CommandCard.jsx  carte d'une commande, avec copie en un clic
│   │   └── SearchBar.jsx
│   ├── context/
│   │   └── ThemeContext.jsx thème clair / sombre
│   ├── data/                mémos de base, au format JSON
│   │   ├── git.json
│   │   ├── html.json
│   │   ├── javascript.json
│   │   └── checklist.json
│   ├── pages/               Home, Git, HtmlCss, JavaScript, Checklist
│   ├── styles/              feuilles de style
│   ├── App.jsx              routes et mise en page
│   └── main.jsx
├── index.html
├── vercel.json              redirection des routes vers l'application (SPA)
├── vite.config.js
└── package.json
```

## Points techniques

- **Un composant générique** : `MemoPage` sert les trois mémos. Une page ne fournit que ses données, son titre et sa clé de stockage
- **Séparation des données et de l'affichage** : ajouter un mémo de base, c'est ajouter une entrée dans un fichier JSON, sans toucher au code
- **Context API** pour le thème, appliqué via l'attribut `data-theme` du document et conservé dans `localStorage`
- **Persistance sans serveur** : commandes personnalisées, groupes de la checklist, cases cochées et thème sont enregistrés dans le navigateur
- **Lecture sûre du stockage** : une donnée absente ou corrompue ne casse pas l'application
- **Accessibilité** : boutons avec `aria-label`, cases de la checklist utilisables au clavier (rôle `checkbox`, touche Entrée)
- **Texte affiché sans risque d'injection** : React échappe les commandes saisies par l'utilisateur

Format d'un mémo de base :

```json
[
  {
    "category": "Démarrer",
    "items": [
      { "id": 1, "cmd": "git init", "desc": "Initialise un nouveau dépôt Git dans le dossier courant" }
    ]
  }
]
```

## Installation en local

Prérequis : [Node.js](https://nodejs.org) 18 ou plus.

```bash
git clone https://github.com/emilie-tankou/Dev-Helper.git
cd Dev-Helper
npm install
npm run dev
```

L'application est accessible sur **http://localhost:5173**.

```bash
npm run build     # version de production dans dist/
npm run preview   # prévisualise cette version
```

## Déploiement

Le site est déployé sur **Vercel** : chaque `git push` sur `main` le redéploie automatiquement. Le fichier `vercel.json` redirige toutes les adresses vers l'application, pour qu'un lien direct comme `/git` ou un rafraîchissement de la page fonctionne avec React Router.

## Ce que ce projet m'a appris

- Découper une interface en composants réutilisables, et construire une page générique à partir de données
- Gérer l'état avec `useState` et `useEffect`, et partager un état global avec le Context
- Mettre en place un routage côté client avec React Router, et le déployer correctement
- Persister des données dans le navigateur de façon robuste
- Penser l'accessibilité et le mode mobile dès la conception

## Pistes d'amélioration

- Tests automatisés avec Vitest et React Testing Library
- Export et import des commandes personnalisées en JSON, pour les sauvegarder ou les partager
- Ajout de nouvelles sections (React, SQL, PHP, terminal)
- Fonctionnement hors ligne avec une application web progressive (PWA)

## Auteure

Emilie Tankou — [@emilie-tankou](https://github.com/emilie-tankou)