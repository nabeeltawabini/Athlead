# Athlead — Science-Based Lifting

> A community-driven web platform for lifters who train by **biomechanics, not by myth.**
> Built around evidence-based programming, intelligent nutrition, and real anatomical understanding.

**Live site:** _coming soon — see deployment instructions below_
**Discord:** [Join the community](https://discord.gg/Hkar8qQPz)

---

## The Problem

The fitness industry is flooded with noise:
- Random influencer routines with no scientific basis
- "Bro splits" that ignore muscle fiber direction and joint mechanics
- Calorie calculators that give a single number without explaining variance
- Training apps that recommend exercises by name, not by **what the muscle actually does**
- Nutrition advice that pushes aggressive cuts and unsustainable bulks

Most lifters end up confused, plateaued, or injured — not because they don't work hard, but because the information they're given doesn't respect how the body actually works.

---

## The Solution — Athlead

Athlead is a single-page web platform that organizes lifting around **movement function** instead of exercise names. Everything on the site is built on the same principle: *understand the mechanics first, then choose the tool*.

### What the platform does

#### 1. **Movement Function Explorer**
Instead of asking "what's the best chest exercise?", the platform asks:
- *Which fibers are you trying to develop?* (Clavicular vs. Sternocostal)
- *In which plane?* (Sagittal Flexion vs. Transverse Adduction)

Once selected, the user sees:
- An **anatomical illustration** of the movement (highlighted muscle + animated motion arrow)
- A short biomechanical explanation of *why* that movement targets that muscle
- The **top 3 exercises** ranked by how well they match the muscle's fiber path, line of pull, and resistance profile

This works across 14 movement functions covering chest, back, shoulders, legs, and core.

#### 2. **Four Evidence-Based Training Programs**
Each program is selected for a specific reason — high frequency recovery, balanced volume, mechanical plane separation, or hybrid intensity:

- **FBEOD** (Full Body Every Other Day) — Maximizes MPS frequency without exceeding recovery
- **Upper / Lower (UL)** — With biased variants (`ULURULR`, `ULR`) for different recovery profiles
- **PPL-UL Hybrid** — Advanced 5-day fusion for high-volume training
- **Anterior / Posterior** — Splits by movement plane rather than muscle group, reducing joint stress

Each plan downloads as an Excel sheet that lists *movement functions*, not exercise names. The user picks their own exercises from the Explorer based on their equipment.

#### 3. **Nutrition Engine**
A full TDEE calculator (Mifflin-St Jeor) that openly explains its limitations — that NEAT, thyroid output, and adaptive thermogenesis can swing TDEE by ±300 kcal. The number is treated as a starting point, not gospel.

Three nutrition phases:
- **Lean Bulk** (TDEE + 200 kcal)
- **Maingaining** (= TDEE) — recommended default for body recomposition
- **Cutting** with three sub-modes:
  - Aggressive (−40%)
  - Long Sustainable (−20%)
  - **Custom Target** — user inputs `kg of fat to lose` and `weeks`, and the platform calculates the daily deficit using the standard equation `1 kg fat ≈ 7700 kcal`. If the resulting calorie target dips below the safe minimum (1000 kcal), a danger warning displays.

#### 4. **Interactive Macro Sliders**
Real-time sliders for protein (1.6–2.2 g/kg) and fats (20–35% of calories), with carbs auto-balanced from remaining calories. Each slider includes a scientific explainer: protein for MPS (Morton et al.), fats for endocrine function, carbs for glycogen and training intensity.

#### 5. **Macro Card Generator**
Once the user finalizes their numbers, they can generate a high-resolution PNG card branded with Athlead — perfect for Instagram stories or saving for personal records. Built using `html2canvas` with 3× resolution rendering.

#### 6. **Local Storage Persistence**
Everything the user enters — body stats, selected phase, slider positions — is saved to `localStorage` and restored on the next visit. No accounts, no servers, no tracking.

---

## The Discord Community

The Discord server is the **discussion layer** of the platform. It's deliberately *not* a personal-training service.

What the server is **for**:
- Discussing research papers, programming logic, and biomechanical concepts
- Sharing progress, lifts, and form-check videos for community feedback
- Refining program selection based on training experience and goals
- Asking thoughtful questions — and getting reasoned answers from peers

What the server is **not**:
- A free 1-on-1 coaching channel
- A space for low-effort questions ("what should I eat for dinner?")
- A drama or general fitness chat

When users click the Discord button on the site, a modal appears outlining these guidelines. They have to acknowledge the rules before the redirect — this self-selects for serious lifters and keeps the signal-to-noise ratio high.

---

## Tech Stack

Pure, dependency-free frontend:

- **HTML5** — semantic structure, single-file deployment
- **CSS3** — custom properties, grid + flex layouts, smooth animations, fully responsive
- **Vanilla JavaScript** — no frameworks, no build step, no bundler
- **html2canvas** — for the PNG macro card export (only external dependency)
- **Google Fonts** — Inter (UI) + JetBrains Mono (numeric / technical text)

The entire application is a **single `index.html` file**. It can be opened directly in any browser, no server needed.

### Why no framework?
- Loads instantly on mobile (most traffic comes from Instagram bio links)
- Zero build step — easy to maintain and edit
- Works offline once cached
- No tracking, no analytics by default — privacy-respecting

---

## Design Philosophy

| Principle | Implementation |
|---|---|
| **Dark mode only** | Reduces eye strain in low-light gym/lounge browsing |
| **Dark red accent** (`#C8102E`) | Communicates intensity without being aggressive |
| **No motivational fluff** | Every text block is informational or technical |
| **Mobile-first** | Most visitors come from Instagram bio links |
| **Text + SVG only** | No external image URLs that could break |
| **Accessible** | Focus rings, reduced-motion support, semantic HTML |

---

## Project Structure

```
Athlead-byNabeel/
├── index.html                # The entire application (HTML + CSS + JS)
├── Muscle_Functions.json     # Source data for the Movement Explorer
├── Muscle_Functions.xlsx     # Original Excel version of the dataset
├── README.md                 # This file
└── files/                    # (Optional) Workout plan Excel files
    ├── FBEOD.xlsx
    ├── UL.xlsx
    ├── PPL-UL.xlsx
    └── Anterior-Posterior.xlsx
```

---

## Deployment to GitHub Pages

See `DEPLOYMENT.md` for the full step-by-step guide.

Short version:
1. Push this repository to GitHub
2. Settings → Pages → Source: `main` branch / `/root`
3. Site goes live at `https://<your-username>.github.io/<repo-name>`

---

## Roadmap

Future features under consideration:
- 1RM calculator (Epley / Brzycki estimators)
- Dark/Light mode toggle
- Progress tracker with charts (bodyweight, macros over time)
- Direct Instagram Stories share button
- PWA installation for offline access
- Detailed exercise form tips with optional video embeds

---

## License & Credits

Built by **Nabeel Tawabini**.
Movement function data and exercise rankings curated from biomechanical literature and current evidence-based hypertrophy research.

This project is open for personal, educational, and community use. Commercial redistribution requires permission.

---

**For lifters. By a lifter. Science first.**
