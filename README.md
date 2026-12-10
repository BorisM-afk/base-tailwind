# Base Tailwind CSS v4

Projet de départ prêt à compiler avec le CLI officiel de Tailwind (npm, sans CDN).

## Démarrer

Sur les postes de l'IUT, PowerShell bloque `npm` : taper `npm.cmd` et `npx.cmd` (ou ouvrir un terminal Command Prompt).

1. Installer les dépendances une fois : `npm.cmd install`
2. Lancer la surveillance : `Ctrl + Shift + B` (tâche « Tailwind : compiler en continu »), ou `npm.cmd run watch`. Le CSS se recompile à chaque sauvegarde.
3. Clic droit sur `index.html` → **Open with Live Server**

Compiler une fois, sans surveillance : `npm.cmd run build`

## Préparer VS Code

Au choix, du plus complet au plus rapide :

- **Profil à importer** : roue dentée en bas à gauche → Profils → Importer un profil → choisir `.vscode/Tailwind-controle.code-profile`. Il installe les 7 extensions et applique les réglages (IA coupée, sauvegarde auto, terminal Command Prompt) dans un profil séparé, sans toucher à ton VS Code habituel.
- **Extensions recommandées** : ouvrir ce dossier et accepter la proposition de VS Code, ou `Ctrl + Shift + X` puis `@recommended`.
- **Ligne de commande** : section 14 des rappels.
- **Pipette pour les couleurs de la maquette** : section 15 des rappels (outil intégré à Chrome, F12).

## Réviser

1. Lire la section 9 des rappels (marche à suivre) et la refaire dans un dossier vide.
2. Extensions et profil : partie « Préparer VS Code » ci-dessus.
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
