# Lope.works Website — Session Handover

## What This Is

A website for LOPE (https://lope.works), Alastair Brayne's B2B AI consultancy. Built as a static Astro site with Tailwind CSS, deployed to Netlify. The site replaces getitworking.ai — same person, repositioned brand.

## Context Directories

These directories contain significant background material that informed the build:

- `/Users/al/Studio/projects/getitworking_website` — The predecessor website (Vue 3 + Vite + Tailwind). Used as the visual and content template. Many sections were ported verbatim.
- `/Users/al/Studio/projects/lope` — Strategic docs, brand vision, training proposals, GTM plan, funding research. The `training/training-proposal.md` file is particularly important — it defines the modular workshop structure.
- `/Users/al/Library/CloudStorage/Box-Box/Claude/Projects/Lope` — Additional brand context, positioning docs, copy direction, and tone of voice guidelines.

## Tech Stack

- **Astro 6.1** — Static site generator. Chosen over React/Vue because the site needs to load as static HTML so AI crawlers can easily read it.
- **Tailwind CSS 4.2** — Via `@tailwindcss/vite` plugin. No CDN, proper build.
- **No other dependencies.** No component library, no icon font, no runtime JS framework.
- **Netlify** — Deployment target. `netlify.toml` exists at root.
- **Node via nvm** — Path: `/Users/al/.nvm/versions/node/v23.10.0/bin`. The `.claude/launch.json` uses absolute paths because of nvm.

## Current Site Structure

```
src/
├── layouts/Base.astro          # Shared HTML shell, meta, header, footer
├── components/
│   ├── Header.astro            # Fixed nav, scroll-state JS, darkHero prop
│   ├── Footer.astro            # LOPE wordmark + © WhaleyBear Ltd
│   └── ContactCTA.astro        # Email (al@lope.works) + LinkedIn CTA
├── pages/
│   ├── index.astro             # Homepage — hero, problem, fork, about, partners, contact
│   ├── implementations.astro   # AI implementation services + commercial clarity
│   └── training.astro          # Team training — non-technical and technical sections
└── styles/global.css           # Tailwind import + colour scales + base styles
```

### Three pages:

1. **`/`** — Hero → problem narrative → two-card fork → about → partners → contact
2. **`/implementations`** — "Let's get something in production" → 3 service cards → commercial clarity
3. **`/training`** — shared foundation modules → non-technical track → technical track → shared closer

## What Was Decided (and Why)

### Brand: LOPE replaces getitworking.ai
- LOPE is the consultancy brand. getitworking.ai is being fully deprecated.
- ExFu (exfu.ai) is a *separate* brand for 1:1 AI PA coaching. It does NOT appear on lope.works.
- WhaleyBear Ltd is the legal entity behind everything.

### Visual Identity: Blue + Orange, NOT warm amber
- **Decision:** Keep getitworking.ai's blue primary + orange accent colour system.
- **Why:** Al explicitly rejected a warm amber/navy/gold palette I initially built. Called it "boring as fuck." The blue+orange from getitworking has energy and is proven. The Lope brand docs *suggested* warm/amber, but Al's actual preference overrides the docs.
- **Implementation:** CSS custom properties in `global.css` use Tailwind blue scale for primary, with surface neutrals. Orange appears in the hero SVG (Claude logo `#b0937a`, bolt icon `#b0937a`).

### Copy: Port, Don't Rewrite
- **Decision:** Preserve getitworking.ai copy verbatim unless the underlying offering or brand reference has actually changed.
- **Why:** Al created and approved the getitworking copy. I initially rewrote everything "for the new brand" and was correctly told off. A rebrand is a find-and-replace job, not a creative rewrite. Only change what *must* change.
- **What changed:** Brand name references, email (al@lope.works), copyright (WhaleyBear Ltd), SEO metadata, hero headline. The problem section, commercial clarity, about section, partners, and contact CTA are all preserved from getitworking.
- **What's new:** The audience fork section on the homepage, and all content on the training page (no getitworking equivalent existed).

### Writing Style
- Load the `alastair-writing-style` skill before writing any copy.
- Short, sharp, active sentences. Vary length for rhythm. Simple language.
- Frame against audience impact, not self-description ("not 'I help...' — show what changes for the reader").
- No em-dashes. No "navigating." No AI platitudes ("leverage", "harness the power of", "in today's rapidly evolving landscape").
- No "It's X. It's not just Y — it's Z" rhetorical flourish.

### Three Lope Offerings (NOT four)
- **Team Workshops** (hands-on training for technical and non-technical teams)
- **Platform Integrations** (ChatGPT Actions, Claude MCP servers, Google AI discoverability)
- **Custom In-House Agents** (AI embedded into specific high-value workflows)
- The 1:1 "Your AI PA" offering lives under ExFu, NOT Lope. Never include it on lope.works.

### Site Architecture: Front Page as Router
- **Decision:** Homepage presents a two-way fork: "AI implemented for you" → `/implementations`, "Your team confident with AI" → `/training`.
- **Why:** Lope serves two distinct needs. Implementation clients and training clients need to hear different things. A single-page scroll couldn't serve both audiences properly. Earlier iterations tried three fork cards (non-technical/technical/hybrid training) but that was too granular — the training page itself handles audience segmentation internally.
- **The fork sits below the problem narrative** because the "ground shifting" story applies to both audiences. It's the shared context before the paths diverge.

### Hero Headline
- **Current:** "AI agents in production. Your team confident with AI."
- **Why:** Speaks to both forks equally. "In production" is the implementation side. "Confident with AI" is the training side. Arrived at through several iterations — started with getitworking's "Get AI agents and LLM integrations working for your business" which Al found too wordy.
- **The comma was deliberately removed** from an earlier version ("AI agents and LLM integrations, *in production*") at Al's request.

### Hero SVG: Custom Integration Logos
- The animated network diagram in the hero uses actual brand SVG paths for Claude (terracotta `#b0937a`), OpenAI (blue primary-300), and Google ADK (multicolour, 50% opacity).
- These were originally created for getitworking.ai and ported over. They're inline SVGs, not external files.
- Also includes: user icon (centre, largest node), sparkle star, chat bubble, and bolt icon.
- Animation: floating nodes on unique paths, pulsing opacity, connection lines that draw in on load. Respects `prefers-reduced-motion`.

### Training Page: Single Page, Two Tracks
- **Decision:** One `/training` page with sections for non-technical and technical teams, not separate pages.
- **Why:** Earlier version had three separate pages (`/training/non-technical`, `/training/technical`, `/training/hybrid`). Al consolidated this — hybrid teams are naturally addressed by having both sections on one page.
- **Structure:** Shared foundation (everyone starts together) → non-technical track → technical track → shared closer (experiment toolkit, format).
- **Training content is new copy** — no getitworking equivalent. Drawn from `/Users/al/Studio/projects/lope/training/training-proposal.md` which defines 6 modular workshop sessions.

### The Six Training Modules (source material)
1. "Where Are You?" — Adoption orientation + baseline
2. "The 80% You're Not Using" — Core hands-on demo
3. "Not Just for Techies" — Non-technical AI tools (Claude in Excel, browser workflows)
4. "The Prompt Engineer's Not in the Room" — Paired prompt handoff exercise
5. "Your Experiment Toolkit" — Post-workshop scaffolding
6. "What's Next for You?" — Personal commitment round

Non-technical teams get modules 1, 2, 3, 5, 6. Technical teams get 1, 2, 4, 5, 6. Hybrid teams do shared modules together, then split for 3/4.

### Commercial Clarity lives on `/implementations`, not homepage
- **Why:** The "what's achievable now / worth investing next / leave alone" framing, plus the boardroom narrative ("what it cost, what it proved, where it leads"), is specifically relevant to implementation clients who need to justify spend to leadership. Training clients have a different buying psychology.

### Partners Section
- Controlled by `SHOW_PARTNERS = true` flag on the homepage.
- Minimal content — just a statement about having development and business partners in the network. No logos or names yet.

## What Needs Doing Next

These are open items, not started:

1. **Review training page copy** — The training content is new (not ported). It needs Al's eyes on tone and accuracy. The non-technical section especially may need more of the "permission-giving energy" described in the training proposal.
2. **OG image** — No `og-image.png` exists for Lope branding. Needs creating.
3. **Favicon** — Currently using Astro defaults. Needs a Lope-appropriate favicon.
4. **Mobile responsive testing** — Built mobile-first with Tailwind but not formally verified at all breakpoints.
5. **Netlify deployment** — `netlify.toml` exists but the site hasn't been deployed yet.
6. **Git init** — The project directory is not a git repo yet.
7. **Nav links on subpages** — The header "Let's talk" CTA links to `/#contact` which works from subpages, but there's no nav menu to jump between implementations and training.
8. **The "about" section** — Currently on homepage only. Subpage visitors who arrived directly might not see it. Consider whether it needs a presence on subpages too.

## Dev Server

```bash
export PATH="/Users/al/.nvm/versions/node/v23.10.0/bin:$PATH"
npm run dev    # Astro dev server, port 4322
npm run build  # Static build to ./dist/
```

The `.claude/launch.json` is configured for preview tools with absolute node path and `autoPort: true`.

## Memory Files

Three memory files exist in `/Users/al/.claude/projects/-Users-al-Studio-projects-lope-website/memory/`:

- `feedback_copy_changes.md` — Don't rewrite approved copy during rebrands
- `feedback_visual_identity.md` — Blue+orange, not warm amber
- `project_lope_offerings.md` — Three Lope services; ExFu owns 1:1 training

These will be loaded automatically in new sessions.
