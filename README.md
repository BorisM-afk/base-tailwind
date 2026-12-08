# Base Tailwind CSS v4

Projet de départ prêt à compiler avec le CLI officiel de Tailwind (npm, sans CDN).

## Démarrer

1. Installer les dépendances une fois : `npm install`
2. Lancer la surveillance : `npm run watch` (le CSS se recompile à chaque sauvegarde)
3. Clic droit sur `index.html` → **Open with Live Server**

Compiler une fois, sans surveillance : `npm run build`

## Réviser

1. Lire la section 9 des rappels (marche à suivre) et la refaire dans un dossier vide.
2. Extensions : section 14 des rappels.
3. Blocs tout faits : `exemples/blocs.html`.

Pendant le contrôle, les documents autorisés sont le cours en ligne et la doc Tailwind : ce projet sert à s'entraîner.

## Fichiers

- `src/input.css` : point d'entrée Tailwind (`@import`, `@theme`, `@apply`)
- `dist/output.css` : CSS compilé, chargé par `index.html` (à garder dans le zip)
- `index.html` : page de test, mobile first
- `RAPPELS-TAILWIND.md` : rappels des notions du cours et règles du contrôle
- `JUSTIFICATIONS.md` : modèle à remplir
- `exemples/blocs.html` : navigation, hero, cartes, formulaire, pied de page

## Pour un rendu

Mettre dans le zip `package.json` (un seul, à la racine), `index.html`, `JUSTIFICATIONS.md`, `src/` et `dist/`. Ne jamais inclure `node_modules/`.
