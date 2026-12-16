# Hariom Patel — Personal Developer Portfolio

A personal website for Hariom Patel: BCA student, developer, and independent builder. This is **not an agency website**. It focuses on real projects, experiments, the learning process, and direct links to inspect the work.

## Sections

- Personal introduction and illustrated developer workspace
- About / working principles
- Project showcase: Haryomix, Hariom AI, and the developer portfolio
- Interactive Build Atlas connecting projects to the questions and principles behind them
- Shareable Builder DNA mini-quiz with three archetypes, reproducible result links, and no backend
- Build Quest: a three-decision product-reliability scenario with trade-off explanations and a copyable local decision trail
- Visitor-specific three-stop portfolio routes for recruiters, developers and curious explorers, inspired by the reference portfolio profile selector
- Landing Studio with 21 selectable art directions, a live interactive preview, and a full page for each direction. Blueprint Workshop adds a technical drawing-board direction, while Maker’s Museum presents the same real projects as a curated exhibition with CSS-built sculptural displays
- Quick Jump command palette with searchable section navigation using Ctrl/⌘ + K
- Project Autopsy case studies: problem, design choice, evidence, and limitations
- Small interactive Build Lab with Focus, Explore, and Debug modes
- A transparent build/verify/improve workflow
- Notes connected to actual projects and repositories
- Direct contact and GitHub links

## Run locally

Open `index.html` in a browser or start a local server:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Customize

- Update personal copy, project descriptions, contact details and URLs in `index.html`
- Builder DNA is a playful self-reflection quiz, not a validated personality assessment; result links use the `?dna=` query parameter
- Build Quest is a fictional decision simulator, not a scored engineering assessment; choices stay in the browser
- Keep Project Autopsy evidence current; do not publish unverified results, fabricated metrics, or claims about unfinished features
- Update design tokens, responsive layouts and visual treatments in `styles.css`; the Blueprint Workshop has its own page-level tokens and drawing-board components
- Update mobile navigation, reading progress, Build Lab, Builder DNA, Build Quest, Quick Jump, visitor routes, the 20-world entry selector and Landing Studio live preview in `script.js`
- Keep project status honest. The project-card artwork is illustrative, not a screenshot or proof of a feature. The Blueprint Workshop SVG is an explanatory schematic, not live architecture telemetry.
- The Build Lab is a local interaction. It does not call an AI API.

## Research and design principles

This pass was informed by a curated look at personal developer portfolio references and open-source examples, including:
- [emmabostian/developer-portfolios](https://github.com/emmabostian/developer-portfolios) — a large collection of real developer portfolios to study
- [yashovardhan/developer-portfolio](https://github.com/yashovardhan/developer-portfolio) — a lightweight interactive personal-site starter
- [Evavic44/portfolio-ideas](https://github.com/Evavic44/portfolio-ideas) — a curated directory of portfolio examples
- [GitHub developer portfolio topic](https://github.com/topics/developer-portfolio-website)
- [JasonStys/portfolio-case-study-site](https://github.com/JasonStys/portfolio-case-study-site) — evidence-first case studies, verification, and explicit limitations
- [zkblk/case-study-forge](https://github.com/zkblk/case-study-forge) — case-study structure that discourages invented metrics
- [vaibhavmahindru/portfolio-v2.0](https://github.com/vaibhavmahindru/portfolio-v2.0) — interactive system graph, terminal and GitHub activity patterns (reference only)
- [hyeonsangjeon/Repolis](https://github.com/hyeonsangjeon/Repolis) — an unusual way to turn repository metadata into an explorable world (reference only)
- [utkarsh5026/me](https://github.com/utkarsh5026/me) — code-editor-style portfolio with Git history and project navigation (reference only)

The Build Atlas is an original, lightweight project map inspired by the broader idea of interactive project graphs: visitors select nodes to explore project intent, shared principles, and real links. Project Autopsy follows evidence-first case-study patterns found in engineering portfolios: problem, decision, verification, and limitations. Both features are lightweight and use native HTML/CSS/JavaScript; neither fabricates live data. Builder DNA adds a three-question quiz and a reproducible share URL, without collecting answers or sending them to a server. The design emphasizes inspectable work, a clear personal point of view, honest project status, original CSS-built illustrations, responsive behavior, keyboard access, and reduced-motion support. It does not copy a complete site or proprietary visual assets.

## Validation status

The `qa-check.py` source check validates the homepage and all 20 themed pages, selector/page parity, preview hooks, duplicate IDs, in-page anchors, local assets, landmarks, and required responsive/reduced-motion styles. Run `python3 qa-check.py` and `node --check script.js` from the repository root. No live deployment, real-device browser session, automated accessibility audit, or Lighthouse/PageSpeed run has been completed. This remains a working branch, not a claim of verified production readiness.


## New concept: Blueprint Workshop

Blueprint Workshop is a technical drawing-board direction rather than another palette swap: navy drafting paper, fine construction grids, dimension marks, amber reference points, and an isometric project schematic. Its drawing index links directly to Haryomix, Hariom AI, and the personal portfolio. The diagram is labelled as explanatory rather than live telemetry, and the page keeps project capabilities and status deliberately factual. It is selectable in both the entry chooser and the Landing Studio preview; the preview can open the dedicated `worlds/blueprint.html` page.


## New concept: Maker’s Museum

Maker’s Museum treats the portfolio as a small, ongoing exhibition rather than a dashboard or a technical diagram. It uses a forest-green gallery shell, warm limestone display room, brass accession labels, CSS-built sculptural plinths, and a three-exhibit collection for Haryomix, Hariom AI, and the developer portfolio. The exhibit notes describe each project’s real intent and link to its actual destination; they do not imply that every planned feature is complete. The artwork is CSS illustration, not a screenshot. The concept is available in the entry selector and Landing Studio live preview and opens worlds/museum.html.


## New concept: Patchbay

Patchbay is a modular signal-flow direction, distinct from Blueprint Workshop's drafting-board schematic and Maker’s Museum's curated gallery. It uses a dark hardware-inspired control surface, labelled channel strips, routed SVG cable paths, jack details and a four-stage signal workflow. The channels point to Hariom's real Haryomix student workspace, Hariom AI personal-assistant experiment, and developer portfolio; the final bus represents the build/verify method. Cable routes are illustrative and do not claim live product integrations or telemetry. Patchbay is selectable in the entry experience and Landing Studio live preview, with a dedicated responsive page at `worlds/patchbay.html`. It includes native links, a skip link, labelled navigation, and reduced-motion handling for cable animation.


## New concept: Departure Board

Departure Board uses the visual language of urban transit wayfinding: a dark station information board, route bands, platform labels, destination codes and a clear hierarchy for choosing where to go next. It is intentionally distinct from the existing project dashboard, Blueprint schematic, and Patchbay signal-routing metaphor. The three destinations link to Hariom's real Haryomix student workspace, Hariom AI source repository, and personal portfolio. Platform numbers are illustrative labels only; there are no invented departure times, live statuses, usage figures or transport claims. The concept is selectable in the entry chooser and Landing Studio live preview and has a dedicated responsive page at `worlds/departure.html`. It includes a skip link, labelled navigation, keyboard-visible focus, semantic destination links, and reduced-motion handling.
