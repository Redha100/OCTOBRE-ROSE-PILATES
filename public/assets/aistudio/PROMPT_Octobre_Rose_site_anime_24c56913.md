# PROMPT — Site de présentation animé « OCTOBRE ROSE » · AZ Mall Grand Oran

Copy everything below the line into Claude.

---

## ROLE
You are a senior creative director and front-end motion designer. Build a **single-file, animated presentation website** (one `index.html`, inline CSS + vanilla JS, no build step, no frameworks) for the **Octobre Rose** breast-cancer-awareness event organised by **AZ Communication** at **AZ Mall Grand Oran** (and AZ Mall Grand Mosta). It replaces a 12-slide PowerPoint used to present the event to partners and sponsors. It must feel like a premium, emotional, editorial experience — not a template, not a generic pink landing page.

**All visible text is in French** (plus the two Arabic lines given). Use the content exactly as provided in the CONTENT section — do not invent facts, names, prices, dates or prizes.

## CREATIVE CONCEPT — « Le temps compte »
The original cover shows a woman in a pink suit holding a pink alarm clock, and the slogan is **« Challenge ta santé, ekchefi bekri ! »** (discover it early). Build the whole site around two motifs:
1. **The satin pink ribbon** — a continuous ribbon line that "draws itself" (SVG stroke animation) and threads through the sections as the user scrolls, like a guiding thread.
2. **The clock / time** — a ticking pink clock on the cover, subtle clock-tick micro-interactions, and a progress indicator styled as a clock ring. Message: early screening = winning time.
Secondary motif: **strength & combat** (the pink boxing glove on slide 2) — confident, empowering, never sad or clinical.

Tone: warm, feminine, strong, solidarity. Elegant like a fashion editorial, joyful like a family event at the mall.

## ART DIRECTION
- **Palette** (CSS variables): deep plum/ink `#2B0F1E` (dark sections), satin rose `#E8457A` (primary), blush `#F8D9E2`, powder `#FFF4F7` (light sections), soft gold `#C9A45C` (Gold sponsor + accents), silver `#B8BCC6`, bronze `#B07A4A`. Use satin-like gradients (rose → blush with a soft highlight sweep) for the ribbon and key surfaces.
- **Typography** (Google Fonts): a high-contrast display serif for titles (e.g. *Fraunces* or *Playfair Display*, italic for emotional words), a clean geometric sans for body (e.g. *Manrope* or *Outfit*), and for Arabic *Amiri* (proverb) and *Reem Kufi* (« طومبولا »). Huge, confident type sizes on titles (clamp-based, responsive).
- Alternate dark plum and light blush sections for rhythm. Generous whitespace, asymmetric editorial layouts, thin gold hairlines, oversized numerals.
- Subtle grain/noise overlay and soft blurred rose "bokeh" blobs drifting in the background.
- Header: small fixed « AZ | COMMUNICATION » wordmark (typeset, no fake logo) + slide counter « 01 / 12 ».

## NAVIGATION & STRUCTURE
- 12 full-viewport sections = 12 slides, vertical scroll with `scroll-snap` (proximity, so long sections on mobile stay readable).
- Keyboard: ↑/↓, PageUp/PageDown, Space, Home/End. Side dot navigation with slide names on hover. Thin rose progress bar at the top.
- A **« Mode présentation »** button (F key) that goes fullscreen and turns navigation into slide-by-slide paging, for use on a projector in a sponsor meeting.
- Each section animates in when it enters the viewport (IntersectionObserver): staggered reveals, text masks sliding up line by line, numbers counting up.
- Respect `prefers-reduced-motion` (disable heavy motion, keep fades). Semantic HTML, alt texts, AA contrast, visible focus states. Fully responsive (desktop 1920 projector → mobile 375).

## IMAGES
There are no photos yet. Every photo slot must:
- try to load a local file from `assets/` (names listed per slide), and
- if missing, fall back gracefully to an elegant illustrated placeholder (SVG/CSS art in the palette, with the caption) — never a broken image icon.
Draw the cover visual, the clock, the ribbon and the boxing glove as **custom inline SVG** illustrations.

## CONTENT — SLIDE BY SLIDE (text corrected, use as-is)

### 01 · Couverture (dark plum)
- « AZ | COMMUNICATION »
- **OCTOBRE ROSE** — giant title, letters revealing one by one with a satin sheen sweeping across.
- « PILATES & ATELIERS PRATIQUES »
- Visual: stylised woman silhouette in a pink suit holding a **pink alarm clock** whose second hand really ticks; a satin ribbon draws itself around her. Pink petals drift slowly (canvas). Scroll cue: small animated ribbon tail « Découvrir ».
- Optional photo: `assets/cover.jpg`.

### 02 · Challenge ta santé (light blush)
- Title: **« CHALLENGE TA SANTÉ, EKCHEFI BEKRI ! »** — the word *bekri* highlighted with an animated hand-drawn underline.
- « Chaque année, à l'arrivée de l'automne, le Ruban Rose devient le symbole d'un combat universel : celui de la lutte contre le cancer du sein. »
- « Organisée tout au long du mois d'octobre, la campagne Octobre Rose réunit associations, professionnels de santé et citoyens autour d'un objectif commun : »
- Three huge kinetic words that punch in one after another (boxing-glove rhythm): **INFORMER · SENSIBILISER · DÉPISTER PRÉCOCEMENT**
- **NOTRE OBJECTIF** card: « Mettre l'accent sur l'importance du dépistage précoce. » / « La nécessité d'avoir une bonne hygiène de vie. »
- Arabic proverb, RTL, calligraphic, centred, gold: **العقل السليم في الجسم السليم** (`lang="ar" dir="rtl"`, letters must stay connected — no letter-spacing, no per-letter animation on Arabic).
- Visual: SVG **pink boxing glove with a pink ribbon** that does a small "punch" when the three words appear.

### 03 · Ateliers pratiques (dark plum)
- Two date "tickets" (perforated-ticket design, flip in):
  - **ORAN — 22 OCTOBRE · AZ MALL GRAND ORAN**
  - **MOSTAGANEM — 23 OCTOBRE · AZ MALL GRAND MOSTA**
- Title **ATELIERS PRATIQUES**, then 4 large cards (hover: lift + ribbon corner):
  1. **TALK-SHOW / QAADA : « PAROLES DE FEMMES, SANS TABOU »** — Format : sur la scène au niveau du Food court. « Des témoignages de femmes venant d'associations de lutte contre le cancer du sein partageront leurs parcours, leurs astuces et leur force dans une atmosphère de grande solidarité, et cela avec l'intervention de Dr Dahane, psychologue, et d'un médecin oncologue, le tout animé par Soltani Ali en guise de modérateur (il expliquera à l'assistance, avec des mots très simples, l'importance du dépistage précoce). »
  2. **ATELIER AUTO-PALPATION DISCRÈTE** — « Explication des gestes de dépistage sur mannequins avec une sage-femme. »
  3. **L'ATELIER « TURBAN & FOULARD STYLING »** — Concept : « Atelier pratique et amusant d'apprentissage des techniques élégantes de nouage de foulards / turbans et soins doux de la peau fragilisée. » (Animated icon: a scarf knotting itself.)
  4. **SHOW DU CLOWN PITCHOU** — « Pour les enfants : Pitchou le Clown, avec les princesses, rassemblera les enfants autour d'ateliers créatifs : » fabrication de fleurs en papier rose · atelier bracelet · atelier fabrication de nœuds roses. (Playful style for this card only: confetti burst on hover, paper flower icons.)

### 04 · Ateliers divers (light blush)
- Title **ATELIERS DIVERS**
- Hero feature: **L'ARBRE DES VŒUX (EL FAL)** — « Un espace créatif où chaque femme accroche un mot d'espoir ou une invocation (dou'a) sur un arbre ou un tableau. » → **Interactive**: an SVG tree; visitors type a short word (or click suggestions: « Espoir », « Courage », « Santé », « Force », « أمل ») and a pink paper tag gently swings onto a branch. Stored in memory only.
- **UNE EXPOSITION D'ARTISANAT** — « Des stands pour promouvoir l'artisanat local. »
- Grid of workshop tiles with custom line icons, staggered reveal; tiles marked Mostaganem get a small « MOSTAGANEM » badge:
  - Atelier de naturopathie
  - Atelier gestes de premiers secours
  - Atelier de fabrication de produits beauté bio
  - Atelier poterie
  - Atelier de fabrication de bougies — Mostaganem
  - Atelier peinture sur objets — Mostaganem

### 05 · Octobre Rose 2024 (dark plum)
- « AZ | COMMUNICATION » · **OCTOBRE ROSE 2024** (the « 2024 » as huge outlined numerals).
- Polaroid-style photo collage, slightly rotated, dropping in one by one; click to open a lightbox:
  - `assets/2024-talk-show.jpg` — Talk-show
  - `assets/2024-temoignage.jpg` — Témoignage sur scène
  - `assets/2024-pitchou.jpg` — Le clown Pitchou avec les enfants
  - `assets/2024-atelier-enfants.jpg` — Atelier enfants

### 06 · Avec la présence de (light blush)
- « AZ | COMMUNICATION » · **AVEC LA PRÉSENCE DE**
- 4 portrait cards (arched/oval frames with a ribbon border that draws on reveal):
  - **Samia Ouar** — Influenceuse (`assets/samia-ouar.jpg`)
  - **Dr Dahane** — Psychologue (`assets/dr-dahane.jpg`)
  - **Médecin oncologue** — « Photo à venir » (`assets/oncologue.jpg`, elegant placeholder)
  - **Soltani Ali** — Pitchou Art · Clown (`assets/soltani-ali.jpg`)

### 07 · Tombola (dark plum, festive)
- « PLEIN DE CADEAUX » · **TOMBOLA** · **طومبولا** (RTL, Reem Kufi)
- Three gift boxes that open (lid pops, ribbon unties) to reveal animated counters:
  **03 WEEK-ENDS · 03 SPAS · 02 DÎNERS**
- « Participez à l'un des ateliers et déposez votre participation dans l'urne pour tenter votre chance au tirage au sort en fin de journée. »
- Light confetti burst when the section is reached (once).

### 08 · Niveaux de sponsoring (light, premium)
- Title **NOUS PROPOSONS TROIS NIVEAUX DE SPONSORING**
- Three tier cards, metallic-foil gradients (gold / silver / bronze) with a shine sweep on hover; Gold card larger and centred ("Recommandé"). Price counts up on reveal.
- **GOLD · 300 000 DA**
  - Visibilité de l'événement sur les réseaux sociaux d'AZ Mall et d'AZ Communication, ainsi que via des influenceurs.
  - Insertion du logo du sponsor sur la maquette de l'événement.
  - AZ Communication offre 02 semaines d'affichage gratuit sur les supports suivants : écran géant, fronton AZ Market, totem RDC.
- **SILVER · 200 000 DA**
  - Visibilité de l'événement sur les réseaux sociaux d'AZ Mall et d'AZ Communication, ainsi que via des influenceurs.
  - Insertion du logo du sponsor sur la maquette de l'événement.
  - AZ Communication offre 02 semaines d'affichage gratuit sur les supports suivants : écran ruban, totem ASC et 3e étage.
- **BRONZE · 100 000 DA**
  - Visibilité de l'événement sur les réseaux sociaux d'AZ Mall et d'AZ Communication, ainsi que via des influenceurs.
  - Insertion du logo du sponsor sur la maquette de l'événement.
  - AZ Communication offre 02 semaines d'affichage gratuit sur les supports suivants : totems du 3e étage et un écran portrait.
- Each support name in the lists links (scroll) to its mockup in slides 09–11.

### 09 · 10 · 11 · Supports de communication (dark plum)
Title on each: **SUPPORT DE COMMUNICATION**. Build **live CSS/SVG mockups** of each physical display placed in a stylised mall setting (simple line-art floor, soft light), each showing an animated campaign visual. The campaign visual = plum background, satin ribbon drawing itself, « OCTOBRE ROSE », « INFORMER, SENSIBILISER, DÉPISTER PRÉCOCEMENT. », and the footer « AZ | COMMUNICATION · AZ MALL ». Adapt the layout to each format:
- **09:** **ÉCRAN TOTEM** (tall portrait, 9:16, content loops like digital signage) · **ÉCRAN GÉANT** (wide 16:9 LED screen, slow ribbon animation + scanline glow).
- **10:** **BANNER** (vertical hanging banner, gentle sway) · **SNAPUP** (roll-up stand that unrolls upward on reveal).
- **11:** **ÉCRAN FRONTON** (very wide façade screen above the entrance) · **ÉCRAN RUBAN** (thin ultra-wide LED strip with the text scrolling as a marquee). These two show only « AZ | COMMUNICATION », « AZ MALL », « INFORMER, SENSIBILISER, DÉPISTER PRÉCOCEMENT. ».
- Label each mockup with an elegant caption + format chip. A sponsor-logo slot (dashed, « Votre logo ici ») appears on each mockup when hovered — this sells the sponsoring.

### 12 · Merci (dark plum → rose gradient)
- « AZ | COMMUNICATION » · « AZ MALL · GRAND ORAN »
- **MERCI À VOUS** — huge, the ribbon from slide 1 completes its journey and ties into a final bow around the words; petals fall once more.
- Small « Revenir au début » button (ribbon arrow).

## MOTION SYSTEM
- Easing: `cubic-bezier(.2,.8,.2,1)` for reveals, springy overshoot only for playful elements (gifts, Pitchou, glove punch).
- Durations 600–1200 ms, stagger 80–120 ms. Nothing loops aggressively; loops (clock, petals, marquee, signage) are slow and calm.
- Use CSS transforms/opacity only (60 fps), `will-change` sparingly, pause off-screen animations.
- Parallax: background blobs and ribbon move at different speeds on scroll (subtle, max 40px).

## QUALITY BAR
- Must look like a top agency built it for a luxury mall — balanced, intentional, no clip-art, no emoji, no stock-template feel.
- No placeholder lorem ipsum. No invented logos (typeset « AZ | COMMUNICATION » and « AZ MALL » as text).
- Arabic must render correctly: correct shaping, RTL, never split letters into spans.
- Test at 1920×1080, 1366×768 and 375×812; nothing overflows; text readable on a projector.
- Deliver the complete `index.html` in one piece, followed by a short list of the `assets/` filenames the client can drop in.

## TO CONFIRM WITH THE CLIENT (do not block, just keep as written)
- « Fronton AZ Market » (original slide read « Fronton Az marfiet »).
- Original slide 1 says « PILATES & ATELIERS PRATIQUES » but no Pilates session appears in the programme — keep the title as is.
