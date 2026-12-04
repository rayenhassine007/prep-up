# Prep'Up: everything Claude needs to know

Rebuilt from the old Claude Code session (Aug to Dec 3, 2026, ~370 messages, read in full).
Put this file at the root of the repo: Claude Code reads it at the start of every session.
Full detailed history: `docs/prepup-session-history.md`.

Repo: `rayenhassine007/prep-up` (public) · Live: https://prep-upp.com · Test: https://test.prep-upp.com
Hosting: Vercel (DNS managed by Vercel) · Build: `vite build && node scripts/prerender.mjs` · Site language: French (+ Arabic on Apprendre à apprendre)
Work branch: `claude/simulateur-rang-filter-responsive-4cz8oq` (linked to test.prep-upp.com, never delete it)

---

## 1. How I want you to work

1. **Do everything yourself.** Don't give me steps to follow; do the work and show me the result.
2. **Reply in French** (I write French, English or a mix). Short and precise.
3. **New feature = questions first.** Read my brief and data, ask all your questions grouped in one message, and wait for my answers before coding. I decide placement, style and rendering.
4. **Never invent data** (coefficients, years, ranks…). Say what's missing and the exact format you need.
5. **Never recalculate my numbers.** Only add what's missing (official coefficient, labels, accents). Validate sources before integrating.
6. **Don't add methodology caveats or explanations I didn't ask for.**
7. **Test site first.** Every change goes on the work branch → test.prep-upp.com. Give me the link to the exact page (and the direct PDF link if any).
   Vercel previews are protected: give `?_vercel_share=` links. **Don't change Vercel settings without asking.**
8. **Merge only when I say "merge to main"** (or "merge"). "ne merge pas" / "wait for my call" = push or open a PR, nothing more. If a later message doesn't say merge, don't merge.
   On merge: PR, merge, re-sync the work branch with main, give me the PR number. If merge is in the same message as the change, skip the test pause.
   If I say "don't push / I'll review", obey, even if a hook asks you to push.
9. **No PR polling, no hourly checks, no scheduled wake-ups.**
10. If the work branch was merged, restart it from latest `main` (cherry-pick), don't stack on old history.
11. Before every push: tests + build. For anything visual: browser check at 320/360/390/412 px and desktop, with screenshots.
12. Show me the diff before pushing when I ask for it. Audit + give me the numbers **before removing** anything.
13. Prod returns 403 to bots: trust Vercel's deployment state. Tell me to hard-refresh if CSS looks old.
14. Keep UI simple (one clickable box beats several buttons). I like **visible animations**: the "Une idée ?" pill floats even with reduced-motion on.

## 2. Hard rules for site content

- **No em dash "—" in any text the site displays** (tests enforce it). Use parentheses, a colon or " - ". En dash "–" is fine.
- **Privacy:** the creator is credited only as **"Rayen, passé par la prépa"**. Never show: last name, prépa school, current school (ENIG), rank, LinkedIn, personal Instagram or email.
- **Rayen built the site alone.** llms.txt "Créateur": une seule personne. À propos heading: "Fait par un ancien prépa, pour les prépas".
- Contact: **contact.prep.upp@gmail.com** (opens Gmail compose in a new tab, not mailto) and Instagram **@prep__upp**.
- Short copy, one idea per card, no paragraph longer than 2 lines on mobile.

## 3. Pages

| Page | Notes |
|---|---|
| `index.html` | Tools grid "La boîte à outils" (Apprendre card same size as the others; empty 3rd cell on row 2 = idea for a 6th card). Tabs **À PROPOS / CONTACT** (`/#contact`, sliding underline, ~0.5s fade, constant height, arrow keys). "Découvrir les outils" smooth ~0.6s scroll. No micro-survey on home. |
| `calculateur.html` | Calculateur de rang + **Simulateur de rang** + **Notes à viser** (target rank → notes, solved against the forward model; school picker). Notes à viser = 2ème année concours (sessions 2025/2024/2020): don't change it. **1ère année mode** is separate: S1/S2, "Détailler" with 15/35/50 or 15/25/20/40 weights, annual = (2×S1+3×S2)/5, `coefficients_1ere_annee.json`, **no Sport**. Wishlist "Mes vœux" (name line, then meta + ↑↓✕). Reference year 2024 / 2025 / "2024 + 2025". Link card "🏛️ Places ouvertes 2026 …" opens places-2026. |
| `places-2026.html` | Places by school and speciality (JORT decree). Not a homepage card. |
| `chapitres-concours.html` | Chapter frequency at the concours. Rules below. |
| `ressources.html` | Pills: **"Tout voir" first**, then MP (default), PC, PT, BG. "Tout voir" = nested `<details>` filière → année → matières, closed by default, opened during a search. Accent-insensitive search (`src/search.js normalizeText()`). **Favoris ★ + "Récemment ouvert"** (last 15, localStorage). Facebook/Instagram/Messenger/TikTok in-app browser banner ("Ouvrir dans Chrome" on Android, steps on iPhone, "Copier le lien"). |
| `apprendre-a-apprendre.html` | FR + **AR** (toggle; RTL, localStorage, `?lang=ar`, Western digits, Arabic font loaded only in AR; small round "AR" button right of the sticky bar on mobile). Dictionary `apprendre-i18n.js` (~140 keys); a test checks FR HTML == dictionary and AR complete. Order: hero ("Lecture : 3 min") → **Comment ton cerveau apprend** (long version, flipper diagram, chunking) → quiz (6 questions → "Tes priorités : méthode 1, 4…") → method cards (title + action line, then grey text toggles "Pourquoi ? ⌄" / "En prépa ⌄", not pill buttons) → planner J+1/3/7/14/30 (no edit, **no .ics export**: removed) → Les pièges → Spécial concours / jour J (dropdown per point, printable) → FAQ (+ FAQPage JSON-LD). **Pomodoro = 60 min + 10 min pause** (button opens Rakezly). No Coursera credit paragraph. Sticky pills Test · Méthodes · Outil on mobile. |

**Footer (every page):** the tools including Apprendre à apprendre, and Contact (`/#contact`, Arabic: "اتصل بنا"). "Une idée ?" is NOT in the footer.

**Feedback (FormSubmit → contact.prep.upp@gmail.com, each with its own subject):**
- **"Une idée ?"** floating pill (every page; ✕ hides it only for the current page view; floats 9 px / 3 s) → "Prep'Up : retour visiteur". Honeypot, 10-character minimum, page context attached. Contact field: "Tu veux une réponse ? Laisse un contact" / "Instagram, mail, WhatsApp, Facebook : celui que tu préfères, je te réponds dessus. Facultatif."
- **"Cette page t'a servi ?"** micro-survey (tool pages only) → "Prep'Up : micro-sondage". **Non** → "Pourquoi non ? Dis-nous ce qui t'a manqué." (Passer / Envoyer).
- **"Proposer une ressource"** → "Prep'Up : nouvelle ressource proposée" (titre, filière, année, link or PDF; the link field refuses email addresses). Arrives as "Here's what they had to say:" tables.
- Empty emails "New submission from https://prep-upp.com/" = bots.

## 4. Chapitres concours page

- Data: `prepuppchapitresconcours*.json`; logic `src/lib/chapitres-logic.js`, `chapitres.js`. Filières MP, T, BG, PC (4 filières, 19 épreuves, ~312 chapters at last merge).
- **Window: 2017–2026 (10 sessions)** for every filière. Bands are recalculated with the rule published on the page.
- Unanalysed session = dotted empty cell; a dash = really "non rencontré".
- A never-seen (0/N) chapter whose name matches a seen chapter is not listed. Entries for both years are merged (`annee_programme: [1, 2]`).
- No "(1re année)/(2e année)" (cleaned at display time with `propre()`), no "niveau sous-chapitre" pill, no year filter or indicator, no revision advice, physique hours hidden. It shows history, not predictions. `-interne` files are never published.
- BG Informatique épreuve removed. Sub-chapter declaration is "all or none" per épreuve.
- The dropdown opens **directly under the clicked row**: one block scale-fade 0.96→1 from the top + fade, **0.24 s**, no cascade. Reduced-motion = instant.
- `scripts/prerender.mjs` duplicates the render logic of places/ressources/chapitres: port every change there.

## 5. Repo

- `src/`: simulateur.js, places.js, ressources.js (+ ressources-logic.js), chapitres.js, feedback.js (+ feedback-logic.js), navigateur-integre.js, search.js, ui.js (fade-in observer), lib/, styles/main.css, data/ (ressources.json, rangs_2024_capacites_2025.json, places2026.json, coefficients.json, coefficients_1ere_annee.json, chapitres data).
- `public/`: logo, icons, og-image.png 1200x630, `sources/*.pdf`, sitemap.xml, robots.txt, llms.txt, IndexNow key `4d4c3abd0296621e5a6111d8a7ab4203.txt`.
- `scripts/`: prerender.mjs, indexnow.mjs, indexnow-logic.mjs. `.github/workflows/indexnow.yml` runs after each production deploy.
- `tests/`: vitest + playwright (156 unit, ~20 e2e at last count). Don't move folders.
- Pitfalls: `overflow-x: hidden` on both html and body = double scrollbar; an unclosed CSS rule breaks the minifier; closed `<details>` cards must be excluded from the ui.js fade-in.

## 6. Ressources (`src/data/ressources.json`)

Schema: `{ "filieres": { "<MP|PC|PT|BG>": { "<1ère année|2ème année|1ère et 2ème année>": [ { "matiere", "items": [ { "titre", "type", "url" } ] } ] } } }`. On the site, the schools' section **T = PT**.

- **Never create a new matière**; if a name doesn't match exactly, stop and ask.
- Add at the end of the matière's list in the given order (single docs: next to related entries). Never touch existing links. Skip URLs already in the same matière.
- Write with `JSON.stringify(data, null, 2)` + final newline.
- Drive folder → `drive/folders/ID`, type "Drive". Drive file → `https://drive.google.com/file/d/ID/view`, type **"PDF"**.
- **Title format:** `Sujet - Détail - Type (Auteur, établissement année) - FILIÈRE`, e.g. `Nombres complexes et trigonométrie - Cours (Prof. Nouir, ISSAT Mahdia 2026-2027) - MP`.
- **Informatique lists stay identical across MP, PC, PT, BG.** A shared link across filières is not a duplicate.
- Only **public** Drive links. Strip `?fbclid=…`. If I say links were checked in visitor mode, don't re-check.
- **Submitted PDF:** open it and check what it really is (the form's type is often wrong; scans → read pages as images). Place by content, write a proper title, host in `public/sources/<slug>.pdf` (link to the author's Drive if the PDF carries their name/email). A chapter in every filière's programme can go in all of them (say so). Flag non-prépa material. PR without merging, wait for "merge".
- **Dead-link check:** every Drive link via the Drive connector's permissions (the proxy blocks drive.google.com), each negative verified twice. Dead = access request, blank page, deleted. **Keep MEGA links** (skip unless asked). Check `/sources/` PDFs exist. Table of dead entries, **ask before removing**.

## 7. Rank data

- `rang_min`, `rang_max` (2024), `capacite`, `r2025: [min,max] | null`. One number (only the last admitted rank) → `[null, X]` (2024: `rang_min: null`, `rang_max: X`); range → `[min, max]`; missing → `null`; never `[X, null]`.
- Updates from pasted data: script with dry-run diff, touch only the targeted fields, keep existing data where my source shows "—".
- **Reference = the simulator as it is live now** (`src/lib/simulateur-logic.js`). Don't change it without my request.
  - Écart = dernier rang admis − ton rang. **Sûr** if écart ≥ 200 (`MARGIN_SUR`), **Probable** if 0 to 199, **Hors de portée** if negative.
  - "Proche de mon rang": accessible rows first (écart ≥ 0, smallest écart first), then Hors de portée (closest negative first: -10 before -15), then rows without a rank.
  - Sorts: Proche de mon rang · Places · Nom (no "Sélectivité"). Default filter "Accessibles" (Sûr + Probable).
  - Rank calculator: optional "+15 points bonus" checkbox, unchecked by default (`src/lib/rank.js`).
- Concours coefficients (`coefficients.json`, Guide du candidat 2021/2026): MP 44, PC 44, T 46, BG 44 (Info 4, Français 3, Anglais 3). Don't change without an authoritative source.

## 8. SEO

Per-page meta, canonical, OG, Twitter, JSON-LD (index; FAQPage on Apprendre). sitemap.xml + robots.txt (add every new page), llms.txt, IndexNow on every deploy, prerender. Test site canonical → prep-upp.com. After big changes: request indexing in Search Console + Bing Webmaster Tools.

## 9. Open items

- ⚠️ Coefficient conflict: my pasted table says 43/43/43 (no BG); the site uses 44/44/46. Which source is right?
- **Last batch never added** (MP2 Physique/Maths/Info, PC2/PT2/BG2 Info, PT2 Physique/Maths): re-send as a file.
- Google Form "lien OU fichier" branching: I must do it (or a Supabase form later).
- Resource form: optional "nom/email pour être crédité" + matière/type fields (n°3); "Quelle matière te manque ?" after "oui" (n°5); Contributeurs page (n°6).
- Rakezly "Envoyer dans Rakezly" link (rakezly.vercel.app): "we'll make this feature after".
- Truncated "Informatique Pour Tous en CPGE" Drive ID (32 chars); 26 MEGA fiches to check by hand; "DS Analyse" folder waiting to be public; re-add YAAKOUB docs if new copies arrive.
- "Rudiments d'arithmétique dans ℤ" apostrophe differs PC vs T.
- Série n°2 Physique (coordonnées) also for MP/PC/BG? Complex-numbers course also for PC/T/BG?
- Should Ressources open on "Tout voir" by default? Show single-value ranks as "~"/"1 admis"? T/BG caveats on chapitres?
- AR mode: AR button side in RTL; Coursera FAQ question keep/remove. Informatique + STA on the chapitres page.
- iPhone in-app banner not tested on a real phone. 5 pending resource proposals (check "MP1-S1-Physique.pdf" before publishing).
- Delete old GitHub branches (12 merged; check the 2 cursor/* first; 3 vercel/*), enable "Automatically delete head branches". Em dash in the GitHub repo description.
- FormSubmit alias instead of the public email. GitHub Actions Node 20 warning.
- Brother's access (GitHub collaborator, Search Console "Full"): to do manually.

## 10. PR history

#5 sort + mobile · rank data 2024/2025 · sitemap · SEO pack · accent search · #19 Notes à viser / 1ère année / Chapitres (+ #20 Cursor) · #31 chapitres T + BG, 2017–2026 · #32 PC chapitres · #34 Une idée ? pill + micro-survey · #35 dead links · #36 Tout voir + in-app banner · #37 série n°2 PT · #38 Apprendre à apprendre FR/AR · #39 footers · #40 IndexNow · #41 3 dead links · #42 Liaisons chimiques · #43 "Nouveau" badge removed · #44 crystallography · #45 Structures algébriques · #46 YAAKOUB dead links · #47 "Pourquoi non ?" · #48 À propos/Contact tabs · #49 llms.txt creator · #50 scroll fix · #51–#52 Nouir, Ferrahi · #53 repo cleanup · #54 duplicates · #55 8 PDF links · #56 DS1 IPEIB · #57 contact field · #58 Physique PC annales · #59 75 links · #60 IPEIS link · #61 L'art de la majoration
