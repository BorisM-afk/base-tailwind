# Base Tailwind CSS v4

Projet de départ prêt à compiler avec le CLI officiel de Tailwind (npm, sans CDN).

## Démarrer

1. Installer les dépendances une fois : `npm install`
2. Lancer la surveillance : `npm run watch` (le CSS se recompile à chaque sauvegarde)
3. Clic droit sur `index.html` → **Open with Live Server**

Compiler une fois, sans surveillance : `npm run build`

## Fichiers

- `src/input.css` : point d'entrée Tailwind (`@import`, `@theme`, `@apply`)
- `dist/output.css` : CSS compilé, chargé par `index.html` (à garder dans le zip)
- `index.html` : page de test, mobile first
- `RAPPELS-TAILWIND.md` : rappels des notions du cours et règles du contrôle

## Pour un rendu

Mettre dans le zip `package.json` (un seul, à la racine), `index.html`, `src/` et `dist/`. Ne jamais inclure `node_modules/`.
