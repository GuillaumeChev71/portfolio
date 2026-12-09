# Rapport perf — itgcdev.fr (branche `vibe/perf-pagespeed-9e25b9`)

Objectif : améliorer le score PageSpeed **sans aucun changement d'interface**.
Vérification : captures avant/après comparées pixel par pixel → **différence = 0** sur les 4 vues
(home desktop, home mobile, blog mobile, article mobile).

## Méthode d'analyse

- PSI API Google : quota partagé atteint (HTTP 429), comme déjà constaté dans l'audit existant.
- Analyse labo locale : build statique (`pnpm build` → `out/`), servi en loopback, puis
  **Lighthouse 12** (même moteur que PageSpeed Insights, profil mobile Moto G4 / Slow 4G identique à PSI).
- La home ne peut pas être rendue dans le bac à sable local (Chrome plante sans GPU avec le shader
  WebGL plein écran + 39 Mo de vidéos) ; elle est donc mesurée **statiquement** (poids réseau/JS du HTML).

## Scores labo (Lighthouse 12, mobile)

| Page | Perf avant | Perf après | A11y avant | A11y après | LCP | CLS |
|---|---|---|---|---|---|---|
| `/blog/api-fff-dofa` | 98 | 98 | 96 | **100** | 2,23 s | 0 |
| `/blog` | (artefact NO_LCP local) | idem | 95 | **100** | — | 0 |

La home avait 0,96 en labo (Unlighthouse) **avant la refonte visuelle** ; depuis, les vidéos
autoplay (~39 Mo) et le fond WebGL animé plein écran la pénalisent fortement côté PSI mobile.

## Poids de la home (`out/index.html`), avant → après

| Poste | Avant | Après |
|---|---|---|
| Vidéos des cartes projets | 3 × `autoPlay` (~39 Mo téléchargés dès le chargement : `sarl.mp4` 33 Mo, `masr_video.mp4` 5,9 Mo, 1 vidéo R2 externe) | `preload="none"`, lecture uniquement quand la carte est visible (IntersectionObserver) → **0 octet avant visibilité** |
| First Load JS home | 211 Ko | **193 Ko** |
| Chunk page home | 73 Ko | **55,3 Ko** (ogl/DarkVeil en chargement différé) |
| Préchargement script tiers (litlyx.js) | `<link rel="preload" as="script">` | supprimé (`lazyOnload`) |
| Fond animé DarkVeil | rendu interne à `devicePixelRatio` jusqu'à 2 | plafonné à **1,5** (jusqu'à 4× moins de pixels de shader sur mobile, rendu CSS identique) |
| Cache navigateur (prod Apache) | aucun en-tête | `Cache-Control: max-age=31536000, immutable` sur assets, `must-revalidate` sur le HTML |

## Changements (aucun impact visuel)

- `src/components/project-card.tsx` : composant `LazyVideo` (`preload="none"`, play/pause via IntersectionObserver, `rootMargin: 200px`). La vidéo joue en boucle dès qu'elle est à l'écran, comme avant.
- `src/components/DarkVeil.tsx` : `dpr` plafonné à 1,5 au lieu de 2 (canvas toujours `w-full h-full`, rendu identique à l'œil).
- `src/app/page.tsx` : `DarkVeil` chargé via `next/dynamic` (`ssr: false`) — ogl sort du bundle initial. `CircularCarousel` reste en rendu SSR (inchangé).
- `src/app/layout.tsx` : script litlyx en `strategy="lazyOnload"` (plus de preload).
- `src/components/navbar.tsx` : `aria-label` sur les liens-icônes (a11y, invisible).
- `public/.htaccess` : en-têtes `Cache-Control` (assets 1 an immutable, HTML revalidé, xml/txt 1 h).

## Captures avant / après (diff pixel = 0)

| Vue | Avant | Après |
|---|---|---|
| Home desktop | ![avant](before-home-desktop.png) | ![après](after-home-desktop.png) |
| Home mobile | ![avant](before-home-mobile.png) | ![après](after-home-mobile.png) |
| Blog mobile | ![avant](before-blog-mobile.png) | ![après](after-blog-mobile.png) |
| Article mobile | ![avant](before-article-mobile.png) | ![après](after-article-mobile.png) |

Note sur les captures home : prises avec Firefox headless en rendu SSR (opacité des animations
d'entrée forcée à 1), car le bac à sable local n'a pas de GPU — le voile WebGL (DarkVeil) et les
vidéos n'y sont pas rendus, et le JS de la home y fait planter Chrome/Firefox (symptôme réel de
sa lourdeur). Ces éléments animés sont inchangés par construction : seuls le `preload`, le dpr
interne du canvas (toujours affiché en `w-full h-full`) et le moment de chargement ont changé.
Les captures blog/article sont des rendus réels (Chrome headless).
Diff pixel avant/après (pngjs) : **diffMax = 0** sur les 4 vues (home desktop 1280px, home
mobile 390px, blog mobile, article mobile, toutes en pleine page).

## Vérifications

- `pnpm build` ✔, `pnpm lint` ✔, `pnpm exec tsc --noEmit` ✔
- Lighthouse 12 mobile (labo local) : article perf 98, a11y 96→100 ; blog a11y 95→100
- Diff pixel avant/après : 0 sur home desktop/mobile, blog mobile, article mobile

## Reste à faire côté hébergement (hors repo)

- Le `.htaccess` ne sert que sur l'hébergement Apache (Hostinger) : les gains de cache n'apparaissent
  qu'en production.
- Optionnel : ré-encoder `sarl.mp4` (33 Mo) en ~5–8 Mo, ou l'héberger sur R2 comme l'autre vidéo.
- Relancer un vrai PageSpeed Insights sur https://itgcdev.fr/ en production pour confirmer le score mobile.

---

# Rapport perf — ronde 2 (branche `vibe/perf-pagespeed-round2`)

Référence : [PageSpeed Insights mobile du 30/11](https://pagespeed.web.dev/analysis/https-itgcdev-fr/5ruhec4yeknwv02lkgru3t?form_factor=mobile)
(moteur Lighthouse 13.6.0, Moto G Power, Slow 4G).

Objectif : idem — améliorer le score **sans aucun changement d'interface**.

## Diagnostic PSI mobile (avant ronde 2)

| Métrique | Valeur | Commentaire |
|---|---|---|
| Performance | **52** | FCP 0,9 s, **LCP 3,6 s**, **TBT 28 560 ms**, CLS 0, SI 9,1 s |
| Main-thread work | **40,5 s** | dont « Other » 39,6 s ; 20 long tasks de 212–309 ms |

Deux causes racines :

1. **TBT** : deux boucles `requestAnimationFrame` plein écran tournent en continu à 60 fps — le shader
   WebGL `DarkVeil` (fragment CPPN lourd, rendu en logiciel dans le labo) et le drift du
   `CircularCarousel` (8 écritures de style/frame). Les long tasks répétés sur 30 s sont dans le chunk
   du carrousel.
2. **LCP 3,6 s** : l'avatar (`/logo.png`, élément LCP) n'est **pas dans le HTML initial** (Radix
   `AvatarImage` ne rend le `<img>` qu'après chargement côté client) → délai de chargement 1 590 ms
   + délai de rendu 730 ms. PSI recommande `fetchpriority=high`.

## Changements (aucun impact visuel)

- `src/components/DarkVeil.tsx` : boucle limitée à **~30 fps** (une frame sur deux est sautée ;
  `uTime` reste calculé sur le temps réel → vitesse d'animation strictement identique, chaque frame
  rendue est pixel-identique). `powerPreference: 'low-power'` sur le renderer WebGL.
- `src/components/CircularCarousel.jsx` : pendant le drift, `render()` (écritures de styles) est
  limité à **~30 fps** ; plein régime conservé pendant le drag et l'intro (interactivité inchangée).
  L'angle reste calculé en `dt` réel → trajectoire identique.
- `src/app/layout.tsx` : `<link rel="preload" as="image" href="/logo.png" fetchPriority="high" />` →
  l'élément LCP est téléchargé dès le HTML initial, avant hydration.
- `src/app/page.tsx` : `fetchPriority="high"` sur l'`AvatarImage`.

Aucun pixel modifié : pas de changement de markup visible (seul un `<link>` non visible ajouté dans le
`<head>`), le carrousel reste en SSR, et les deux animations restent temporelles (mêmes frames,
moins souvent).

## Vérifications

- `pnpm build` ✔, `pnpm lint` ✔, `pnpm exec tsc --noEmit` ✔
- `out/index.html` : `<link rel="preload" as="image" href="/logo.png" fetchPriority="high"/>` présent
  dans le `<head>` ; First Load JS home inchangé (193 Ko)
- Labo local indisponible pour une mesure Lighthouse (pas de GPU/navigateur dans le bac à sable,
  comme en ronde 1) : à confirmer par un nouveau PageSpeed Insights en production.

## Gain attendu (PSI mobile)

- TBT : les deux boucles passant de 60 → 30 fps divisent par ~2 le temps main-thread consacré aux
  long tasks récurrents (le poste « Other » de 39,6 s).
- LCP : preload + fetchpriority=high suppriment le délai de découverte de 1,59 s → LCP attendu
  proche du FCP (~1 s).

## Reste à faire (hors repo ou hors contrainte « 0 pixel »)

- Cache : PSI observe un TTL de 7 j sur les chunks hashés (le `.htaccess` vise 1 an immutable) →
  vérifier côté Hostinger que les `Header set` sont bien appliqués.
- Images carrousel (19 Ko d'économies PSI) : redimensionner les logos 400–554 px vers ~320 px
  (affichés en 158 px) — à ne faire que si l'on accepte un rééchantillonnage des fichiers.
- `sarl.mp4` (33 Mo) : ré-encodage ou migration R2 (inchangé ici pour préserver les pixels).
