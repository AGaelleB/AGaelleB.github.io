# CLAUDE.md — Portfolio d'Anne-Gaëlle Bonnefoy

Portfolio personnel (développeuse web full-stack junior, École 42 Paris, basée à Toulouse).
Site statique Next.js déployé sur GitHub Pages : https://agaelleb.github.io
Réponds en français, explique tes choix et avance par petites étapes.

## Stack

- **Next.js 16** (App Router) + **React 19** + **TypeScript** (strict)
- **Tailwind CSS v4** (importé dans `app/globals.css`), mais le style est surtout écrit en **styles inline** avec des **variables CSS** (`var(--bg)`, `var(--accent)`…)
- **Framer Motion** pour les animations (apparition au scroll via `useInView`, modale avec `AnimatePresence`)
- `lottie-react`, `lucide-react`, `clsx` (helper `cn` dans `lib/utils.ts`)
- Polices `next/font/google` : Syne (`--font-display`), DM Sans (`--font-body`), JetBrains Mono (`--font-mono`)

## Commandes

- `npm run dev` — serveur de dev sur http://localhost:3000
- `npm run build` — export statique dans `out/` (vérifie aussi les types)
- `npm run lint` — ESLint (config `eslint-config-next`)

## Déploiement

- `next.config.ts` : `output: "export"`, `trailingSlash: true`, `images.unoptimized: true` → pas de serveur, pas d'API routes, pas d'optimisation d'image.
- `.github/workflows/nextjs.yml` : chaque push sur `main` build et publie `out/` sur GitHub Pages. **Pousser sur `main` = mettre en ligne.**

## Organisation

- `app/layout.tsx` — polices, métadonnées, script anti-flash du thème (lit `localStorage.theme` avant le rendu), `AppProvider`, `CustomCursor`, `Navbar`.
- `app/page.tsx` — page unique, sections dans l'ordre : Hero, About, Skills, Projects, Timeline, Contact.
- `app/globals.css` — thèmes sombre (par défaut) / clair via `[data-theme]`, variables de couleurs, rayons, polices, classes `.section-label` et `.section-title`.
- `components/sections/` — une section par fichier (composants client `"use client"`).
- `components/ui/` — `Navbar` (langue, thème, CV) et `CustomCursor`.
- `data/` — contenu **non traduisible** : `projects.ts`, `skills.ts`, `timeline.ts`.
- `lib/store.tsx` — contexte `useApp()` : `lang` (`fr`/`en`, FR par défaut), `theme` (`dark`/`light`), persistés dans `localStorage`.
- `lib/i18n/` — `fr.json`, `en.json` et `useT()` : `t("chemin.pointé")`. Les clés sont typées à partir de `fr.json`.
- `public/` — photos, `CV_AGB_2026.pdf`, visuels des projets dans `public/projects/`.

## Principe : données dans `data/`, textes dans `lib/i18n/`

Chaque élément (projet, étape du parcours) a un `id` dans `data/*.ts` ; ses textes sont dans `fr.json` **et** `en.json` sous la même clé. Toujours mettre à jour les deux fichiers JSON.

### Ajouter un projet

1. Image (et GIF facultatif, montré au survol et dans la modale) dans `public/projects/`.
2. Entrée dans `data/projects.ts` : `id`, `stack` (les 4 premières technos s'affichent sur la carte, le reste en « +N »), `category` (`web` | `mobile` | `fullstack` | `systems`), `image`, `gif?`, `links` (`github?`, `live?` — ne mettre un lien GitHub que si le dépôt est public), `wip?` (badge « En cours »), `team?` (taille de l'équipe, badge « ×N »).
3. Dans `fr.json` et `en.json`, sous `projects.items.<id>` : `title`, `tagline`, `description`, `highlights` (tableau, 8 au maximum lus par la modale).
4. Mettre à jour le compteur « Projets persos » dans `components/sections/About.tsx` si besoin.

L'ordre d'affichage est celui du tableau `projects`.

## Points d'attention

- Les clés de traduction construites dynamiquement sont castées : `` t(`projects.items.${id}.title` as Parameters<typeof t>[0]) ``. Une clé absente renvoie le chemin lui-même (la modale s'en sert pour arrêter la liste des highlights).
- Les logos des compétences viennent du CDN devicon (`data/skills.ts`) ou d'un emoji en SVG data-URL (`icon()`).
- Le site est en français par défaut ; le contenu des pages vient des JSON, pas du code.
- Projets mobiles personnels (TimeQuest, Biscotte, Gagagratte, FoodWatch) : dépôts privés, donc pas de lien GitHub.
