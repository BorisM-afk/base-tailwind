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
