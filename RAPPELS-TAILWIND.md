> **Lire ce fichier proprement dans VS Code :** `Ctrl + Shift + V` (aperçu dans l'onglet).

# Rappels Tailwind CSS v4

Les notions du cours, en aide-mémoire. Pour le détail : la doc Tailwind (tailwindcss.com/docs).

---

## 1. Workflow CLI

```bash
npm install                 # une fois
npm run watch               # à laisser ouvert pendant le travail
npm run build               # compilation ponctuelle
```

Le fichier source contient `@import "tailwindcss";`, la sortie va dans `dist/output.css`.
Pas de CDN (`cdn.tailwindcss.com`) pour un rendu : c'est réservé à l'apprentissage.

## 2. Configuration avec `@theme`

```css
@theme {
  --color-brand: #6b21a8;     /* devient bg-brand, text-brand, border-brand */
  --font-sans: "Inter", sans-serif;
}
```

Les couleurs et polices imposées par un sujet se déclarent ici, puis s'utilisent avec des classes, pas en dur dans le HTML.
`--color-*: initial;` efface toute la palette par défaut.

## 3. Composant avec `@apply`

```css
@layer components {
  .btn-primary {
    @apply rounded-lg bg-brand px-4 py-2 font-bold text-white hover:bg-violet-800;
  }
}
```

Utile pour un élément répété (bouton, badge, champ). Éviter pour la mise en page globale.

## 4. Classes arbitraires

Une classe arbitraire écrit la valeur entre crochets, quand aucune classe prête à l'emploi ne convient :

| Classe | Effet |
|---|---|
| `w-[347px]` | largeur de 347 px |
| `mt-[13px]` | marge haute de 13 px |
| `h-[37px]` | hauteur de 37 px |

Pour une couleur, préférer `@theme` plutôt que `bg-[#ff0000]`.

## 5. Responsive mobile first

- Sans préfixe : tous les écrans, à partir du mobile.
- Préfixe : à partir d'une largeur donnée, vers le haut.

| Préfixe | Largeur minimale |
|---|---|
| `sm:` | 640 px |
| `md:` | 768 px |
| `lg:` | 1024 px |
| `xl:` | 1280 px |
| `2xl:` | 1536 px |

```html
<div class="flex flex-col md:flex-row">...</div>
```

## 6. Flexbox et Grid

- Flexbox : une dimension. `flex`, `flex-col`, `justify-between`, `items-center`.
- Grid : deux dimensions. `grid grid-cols-1 md:grid-cols-3 gap-6`.
- Gouttières : `gap-*` sur le parent, pas des marges sur les enfants.

## 7. États, dark mode et transitions

- `hover:`, `focus:` devant n'importe quelle classe.
- `dark:` suit le réglage système par défaut.
- `transition duration-300 ease-in-out`, `hover:-translate-y-2`, `hover:scale-[1.02]`.

## 8. Règles du contrôle (rappel)

- Pas de CDN, compilation par le CLI obligatoire.
- 3 classes arbitraires au maximum dans tout le projet.
- Le `<title>` contient prénom, nom et numéro de TP.
- Un fichier `JUSTIFICATIONS.md` : 3 classes (ou groupes), où et pourquoi, et l'équivalent CSS.

---

## 9. Marche à suivre, d'un dossier vide au zip

### 1. Créer le dossier et l'ouvrir
Crée un dossier vide, puis Fichier > Ouvrir le dossier. Ouvre le terminal avec Ctrl + ù.

### 2. Installer Tailwind
Deux commandes, une seule fois. Elles créent le package.json et node_modules.

```bash
npm init -y
npm install -D tailwindcss @tailwindcss/cli
```

### 3. Écrire src/input.css
Crée le dossier src et le fichier input.css. Mets les couleurs du sujet à la place des couleurs brand.

```css
@import "tailwindcss";

@theme {
  --color-brand-light: #f3e8ff;
  --color-brand: #6b21a8;
  --color-brand-dark: #4c1d95;
  --font-sans: "Inter", ui-sans-serif, system-ui, sans-serif;
}

@layer components {
  .btn {
    @apply inline-block rounded-lg bg-brand px-4 py-2 text-center font-bold text-white transition duration-300 hover:bg-brand-dark;
  }
}
```

### 4. Écrire index.html
À la racine. Dans le title : prénom, nom et numéro de TP. Aucun CDN.

```html
<!doctype html>
<html lang="fr">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Prénom NOM - TP4</title>
  <link rel="stylesheet" href="dist/output.css">
</head>
<body class="bg-white text-gray-900">

  <!-- les blocs ici -->

</body>
</html>
```

### 5. Lancer la compilation
Laisse ce terminal ouvert. Le CSS se recompile à chaque sauvegarde dans dist/output.css.

```bash
npx @tailwindcss/cli -i ./src/input.css -o ./dist/output.css --watch
```

### 6. Voir la page
Clic droit sur index.html > Open with Live Server. Dans le navigateur, F12 puis la vue adaptative : teste 375 px, 768 px et 1280 px.

### 7. Intégrer bloc par bloc
Navigation, hero, cartes, formulaire, pied de page. Pour chaque bloc : d'abord le mobile sans préfixe, puis md:, puis lg:.

### 8. Écrire JUSTIFICATIONS.md
3 classes ou petits groupes : où, ce qu'ils font, et le CSS classique équivalent.

```markdown
## 1. grid grid-cols-1 md:grid-cols-3
Où : la section des offres.
Effet : 1 colonne sur mobile, 3 à partir de 768 px.
CSS classique : display: grid; grid-template-columns: 1fr; puis, dans @media (min-width: 768px), grid-template-columns: repeat(3, 1fr);
```

### 9. Faire le zip
Sans node_modules. Commande PowerShell (remplace le nom) :

```bash
Compress-Archive -Path package.json,index.html,JUSTIFICATIONS.md,src,dist -DestinationPath NOM_Prenom_WEB3_GroupeX.zip
```

---

## 10. De Bootstrap à Tailwind

| En Bootstrap tu écrivais | En Tailwind tu écris |
|---|---|
| `container` | `mx-auto max-w-5xl px-4` |
| `row + col-12 col-md-6 col-lg-4` | `grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3` |
| `g-4` | `gap-6` |
| `d-flex` | `flex` |
| `flex-column flex-md-row` | `flex-col md:flex-row` |
| `justify-content-between` | `justify-between` |
| `align-items-center` | `items-center` |
| `d-none d-lg-block` | `hidden lg:block` |
| `d-lg-none` | `lg:hidden` |
| `mt-3 (16 px)` | `mt-4` |
| `ms-auto` | `ml-auto` |
| `w-100` | `w-full` |
| `img-fluid` | `max-w-full h-auto` |
| `fw-bold` | `font-bold` |
| `text-lg-start` | `lg:text-left` |
| `fs-1` | `text-4xl` |
| `text-secondary` | `text-gray-500` |
| `bg-light` | `bg-gray-100` |
| `rounded-3` | `rounded-lg` |
| `rounded-pill` | `rounded-full` |
| `shadow` | `shadow-md` |
| `btn btn-primary` | ta classe .btn créée avec @apply |
| `card` | `rounded-2xl border shadow-md overflow-hidden` |

---

## 11. Blocs prêts à adapter

Voir le rendu : `npm run build`, puis ouvrir `exemples/blocs.html` avec Live Server.

### Barre de navigation
_Bootstrap : navbar_

```html
<header class="border-b border-gray-200">
  <nav class="mx-auto flex max-w-5xl items-center justify-between p-4">
    <a href="#" class="text-xl font-extrabold text-brand">Logo</a>

    <!-- Ordinateur : liens visibles dès md -->
    <ul class="hidden gap-6 md:flex">
      <li><a href="#offres" class="hover:text-brand">Offres</a></li>
      <li><a href="#contact" class="hover:text-brand">Contact</a></li>
    </ul>

    <!-- Mobile : menu sans JavaScript -->
    <details class="relative md:hidden">
      <summary class="cursor-pointer rounded-lg border border-gray-300 px-3 py-2">Menu</summary>
      <ul class="absolute right-0 mt-2 w-40 space-y-2 rounded-lg bg-white p-4 shadow-lg">
        <li><a href="#offres">Offres</a></li>
        <li><a href="#contact">Contact</a></li>
      </ul>
    </details>
  </nav>
</header>
```

### Hero (texte + image)
_Bootstrap : row et col-md-6_

```html
<section class="mx-auto grid max-w-5xl items-center gap-8 px-4 py-12 md:grid-cols-2">
  <div class="text-center md:text-left">
    <h1 class="text-4xl font-extrabold lg:text-5xl">Un titre clair et fort</h1>
    <p class="mt-4 text-lg text-gray-600">Une phrase qui explique l'offre.</p>
    <a href="#offres" class="btn mt-6">Voir les offres</a>
  </div>
  <img src="https://images.unsplash.com/photo-1564013799919-ab600027ffc6?w=800" alt="Villa avec piscine" class="h-64 w-full rounded-2xl object-cover md:h-80">
</section>
```

### Grille de cartes
_Bootstrap : row-cols et card_

```html
<section id="offres" class="mx-auto max-w-5xl px-4 py-12">
  <h2 class="text-center text-3xl font-bold">Nos offres</h2>
  <div class="mt-8 grid grid-cols-1 gap-6 md:grid-cols-2 lg:grid-cols-3">
    <article class="overflow-hidden rounded-2xl border border-gray-100 shadow-md transition duration-300 hover:-translate-y-2 hover:shadow-xl">
      <img src="https://images.unsplash.com/photo-1564013799919-ab600027ffc6?w=600" alt="Villa" class="h-48 w-full object-cover">
      <div class="p-6">
        <span class="rounded-full bg-brand-light px-3 py-1 text-xs font-bold uppercase tracking-wider text-brand">Populaire</span>
        <h3 class="mt-3 text-xl font-bold">Formule Pro</h3>
        <p class="mt-2 text-gray-500">Description courte de l'offre.</p>
        <p class="mt-4 text-xl font-extrabold">49 € / mois</p>
        <a href="#contact" class="btn mt-4">Choisir</a>
      </div>
    </article>
    <!-- Copier l'article pour les autres cartes -->
  </div>
</section>
```

### Formulaire
_Bootstrap : form-control_

```html
<section id="contact" class="mx-auto max-w-xl px-4 py-12">
  <h2 class="text-3xl font-bold">Contact</h2>
  <form class="mt-6 grid gap-4 sm:grid-cols-2">
    <label class="block">Nom
      <input type="text" class="mt-1 w-full rounded-lg border border-gray-300 p-2 focus:border-brand focus:outline-2 focus:outline-brand">
    </label>
    <label class="block">E-mail
      <input type="email" class="mt-1 w-full rounded-lg border border-gray-300 p-2 focus:border-brand focus:outline-2 focus:outline-brand">
    </label>
    <label class="block sm:col-span-2">Message
      <textarea rows="4" class="mt-1 w-full rounded-lg border border-gray-300 p-2 focus:border-brand focus:outline-2 focus:outline-brand"></textarea>
    </label>
    <button type="submit" class="btn sm:col-span-2">Envoyer</button>
  </form>
</section>
```

### Pied de page
_Bootstrap : d-flex justify-content-between_

```html
<footer class="mt-12 bg-gray-900 text-gray-300">
  <div class="mx-auto flex max-w-5xl flex-col items-center gap-4 p-6 md:flex-row md:justify-between">
    <p>© 2026 Mon site</p>
    <ul class="flex gap-4">
      <li><a href="#" class="hover:text-white">Mentions</a></li>
      <li><a href="#" class="hover:text-white">Contact</a></li>
    </ul>
  </div>
</footer>
```

---

## 12. Plan pour les 2 heures

| Temps | À faire |
|---|---|
| 0 à 10 min | Lire le sujet, noter les 2 couleurs, installer, lancer la compilation |
| 10 à 20 min | @theme, la classe .btn avec @apply, structure header / main / footer |
| 20 à 80 min | Les blocs, en mobile d'abord, puis md: et lg: |
| 80 à 100 min | Respect de la maquette : espacements, typo, couleurs |
| 100 à 110 min | JUSTIFICATIONS.md, title, vérifier les classes entre crochets (3 max) |
| 110 à 120 min | Zip, vérification du contenu, dépôt avant l'heure pile |

---

## 13. Pièges

- La page n'a aucun style : le watch n'est pas lancé, ou le lien dist/output.css est faux.
- Une classe ne marche pas : elle est mal écrite, ou construite en morceaux (écris toujours la classe en entier).
- md:text-center, jamais text-md-center : le préfixe va devant.
- bg-brand ne marche pas : la variable doit s'appeler --color-brand, dans @theme.
- Sans préfixe = mobile. md: veut dire « à partir de 768 px », pas « seulement tablette ».
- md: vaut 768 px comme en Bootstrap, mais lg: vaut 1024 px (992 en Bootstrap).
- Un CDN dans la page fait perdre tout le critère 1.

---

## 14. Extensions VS Code

**Tout installer d'un coup** : copier cette ligne dans le terminal (`Ctrl + ù`) puis Entrée.

```bash
code --install-extension bradlc.vscode-tailwindcss --install-extension austenc.tailwind-docs --install-extension ritwickdey.liveserver --install-extension formulahendry.auto-close-tag --install-extension formulahendry.auto-rename-tag --install-extension ecmel.vscode-html-css --install-extension yzhang.markdown-all-in-one --install-extension enkia.tokyo-night
```

**Si `code` n'est pas reconnu** (VS Code portable) : dans le terminal, aller dans le dossier de VS Code et remplacer `code` par `.\bin\code.cmd`.

**Sans terminal** : ouvrir ce dossier, accepter les extensions recommandées, ou `Ctrl + Shift + X` puis `@recommended`.

**Avec le profil** : roue dentée → Profils → Importer un profil → `.vscode/Tailwind-controle.code-profile` (extensions et réglages d'un coup, dans un profil séparé).

**Compiler sans taper la commande** : `Ctrl + Shift + B` lance la tâche « Tailwind : compiler en continu » (fichier `.vscode/tasks.json`).

| Extension | À quoi ça sert |
|---|---|
| Tailwind CSS IntelliSense | Propose les classes et montre le CSS au survol |
| Tailwind Docs | `Ctrl + Shift + P` puis « Tailwind Docs » : ouvre la bonne page de la doc |
| Live Server | Ouvre le site et le recharge à chaque sauvegarde |
| Auto Close Tag | Ferme la balise toute seule |
| Auto Rename Tag | Renomme la balise fermante avec l'ouvrante |
| HTML CSS Support | Propose tes classes dans le HTML |
| Markdown All in One | Écrire `JUSTIFICATIONS.md` |
| Tokyo Night | Thème (facultatif) |

**Antisèche intégrée** : avec Tailwind CSS IntelliSense, survole une classe (`p-4`, `md:flex`) pour voir le CSS qu'elle produit, et `Ctrl + Espace` dans `class=""` liste toutes les classes possibles, couleurs de ton `@theme` comprises.

Aucune de ces extensions n'est un assistant IA. Pour couper l'IA intégrée à VS Code : réglages, chercher `chat.disableAIFeatures`, cocher. Le dossier `.vscode` de ce projet le fait déjà pour ce projet seulement.

## 15. Prendre une couleur sur la maquette (pipette)

Pas d'extension VS Code fiable pour ça sous Windows : on utilise la pipette intégrée à Chrome, rien à installer.

1. Ouvrir la maquette (image ou PDF) dans Chrome, puis `F12`.
2. Onglet **Elements**, panneau **Styles** : cliquer sur un petit carré de couleur (par exemple `color` sur `body`).
3. Cliquer sur la **pipette**, puis sur la couleur voulue dans la maquette.
4. Passer au format HEX avec les flèches, copier, coller dans `@theme` : `--color-brand: #0f766e;`

La pipette ne voit que ce qui est affiché dans l'onglet Chrome. Sur ton PC perso, PowerToys (Microsoft) a aussi une pipette pour tout l'écran : `Win + Shift + C`.
