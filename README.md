<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:020504,50:112319,100:29543e&height=210&section=header&text=The%20Hostel&fontSize=54&fontColor=e0f0e7&animation=fadeIn&fontAlignY=38&desc=Hostel%201998%20%E2%80%A2%20Burmese%20Supernatural%20Mystery&descAlignY=58&descSize=18" alt="The Hostel animated header" width="100%" />

<p>
  <a href="https://github.com/AungPyaeSoneUCS/TheHostelGame">
    <img src="https://img.shields.io/badge/GitHub-AungPyaeSoneUCS%2FTheHostelGame-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub Repository" />
  </a>
</p>

**A Burmese supernatural mystery visual novel / point-and-click adventure**  
*Investigate the 1998 dormitory haunting through exploration, evidence, and declarative logic.*

[![React](https://img.shields.io/badge/React-19-20232a?logo=react&logoColor=61DAFB)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.8-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Vite](https://img.shields.io/badge/Vite-6-646CFF?logo=vite&logoColor=white)](https://vite.dev/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![PWA](https://img.shields.io/badge/PWA-Installable-5A0FC8?logo=pwa&logoColor=white)](./public/manifest.webmanifest)
[![Prolog](https://img.shields.io/badge/Logic-Prolog-8B0000)](./spirit_labyrinth.pl)

<br/>

<img src="./public/assets/main_menu.jpg" alt="The Hostel main menu" width="900" />

</div>

---

## About

**The Hostel** is a psychological folk-horror mystery set across two timelines.

In **2026**, six university students perform an ancient *nat-calling* ritual inside an abandoned dormitory to uncover the truth behind the unsolved **1998 murder of Mama May**. When the ritual shatters, the protagonist is pulled into a **1998 temporal echo** of the hostel.

To survive, you must explore haunted spaces, collect evidence, solve environmental puzzles, and interrogate two spiritual entities before your composure - and the ritual anchor - collapse.

## Key Features

- **Dual-timeline mystery** - A 2026 séance frames a playable 1998 investigation.
- **Point-and-click exploration** - Inspect rooms, collect clues, unlock routes, and solve puzzles.
- **Declarative game logic** - World rules and puzzle validation are modeled in Prolog (`spirit_labyrinth.pl`) and bridged into TypeScript.
- **Psychological tension systems** - Composure, timed pressure, and consequence-driven choices shape outcomes.
- **Bilingual narrative** - English + Myanmar Unicode (UTF-8) presentation.
- **Atmospheric audio** - Procedural Web Audio effects plus story audio assets.
- **3D/2D hybrid experience** - React UI with Three.js / React Three Fiber scene elements.
- **PWA install support** - Web app manifest + service worker for installable app experience.
- **Mobile & responsive layout** - Viewport/safe-area tuning for desktop and mobile screens.
- **Fullscreen mode** - In-game fullscreen toggle (Pause menu settings).

## Story & Gameplay

### The Two Spirits

| Entity | Role | How They Speak |
|---|---|---|
| **Mama May** | The victim | Speaks in poetic, symbolic riddles. She cannot lie, but her trauma obscures the truth. |
| **Hostel Guardian Nat** | The gatekeeper | Speaks in paired claims where **one is true and one is false**. Discernment is required. |

### Chapter Flow

| Chapter | Title | Focus |
|---|---|---|
| **1** | The Locked Room (Room 4B) | Escape the starting room by inspecting objects, finding keys, and unlocking the door. |
| **2** | Corridors of the Past | Explore east/west wings, lockers, prayer altar, and caretaker office; solve the `290418` padlock. |
| **3** | The Depths & The Seance Climax | Drain the garage, rig the well descent, play May's cassette, and reach the final seance. |

## Tech Stack

| Layer | Tools |
|---|---|
| **Frontend** | React 19, TypeScript 5.8, Vite 6, Tailwind CSS 4, Motion |
| **3D / Rendering** | Three.js, @react-three/fiber, @react-three/drei, Rapier |
| **Game Logic** | SWI-Prolog knowledge base + TypeScript bridge (`src/engine/PrologBridge.ts`) |
| **Audio** | Web Audio API (`src/engine/audioEngine.ts`) + HTML5 audio assets |
| **Routing / UI** | React Router, Lucide icons |

## Quick Start

### Prerequisites

- **Node.js** 18+ (20+ recommended)
- **npm** 9+
- *(Optional)* **SWI-Prolog** 8.x/9.x for standalone Prolog runs/tests

### Run Locally

```bash
# 1) Clone
git clone https://github.com/AungPyaeSoneUCS/TheHostelGame.git
cd TheHostelGame

# 2) Install dependencies
npm install

# 3) (Optional) create local env file
# Windows PowerShell:
Copy-Item .env.example .env
# macOS/Linux:
# cp .env.example .env

# 4) Start dev server
npm run dev
```

Open **http://localhost:3000**

> The current frontend runs locally without API keys. `.env` is ignored by git.

## Scripts

| Command | Description |
|---|---|
| `npm run dev` | Start Vite dev server (`localhost:3000`) |
| `npm run build` | Create production build in `dist/` |
| `npm run preview` | Preview the production build locally |
| `npm run lint` | Run TypeScript checks (`tsc --noEmit`) |
| `npm run typecheck` | Alias for TypeScript checks |
| `npm run clean` | Remove `dist/` and `server.js` (cross-platform) |

## PWA / Mobile / Fullscreen

- **Install as app (PWA):** supported via `public/manifest.webmanifest` + `public/sw.js` (service worker registers in production builds).
- **Fullscreen mode:** open **Pause Menu → Settings** and use the fullscreen toggle.
- **Mobile/responsive:** responsive viewport meta, safe-area support, and mobile-friendly base layout styles are included.

## Project Structure

```text
.
├── public/                  # Static assets (images, audio, models, fonts)
├── src/
│   ├── components/          # Game views, modals, and interactive UI
│   ├── data/                # Game data, routes, items, dialogues
│   ├── engine/              # Prolog bridge + audio engine
│   ├── pages/               # Chapter/page-level screens
│   ├── scene3d/             # 3D scene components
│   ├── store/               # Game state/context
│   └── ui/                  # Shared UI/design system pieces
├── docs/                    # Design/phase/technical documentation
├── lore/                    # Story bible, characters, clues, timeline
├── spirit_labyrinth.pl      # Prolog knowledge base / rules
└── dev_terminal_test.pl     # Prolog terminal test entry
```

## Documentation

- [Project Documentation](./docs/PROJECT_DOCUMENTATION.md)
- [Architecture & Prolog Guide](./PROLOG_AND_ARCHITECTURE_GUIDE.md)
- [Design System](./docs/DESIGN_SYSTEM.md)
- [Co-Authoring Guide](./docs/CO_AUTHORING.md)
- [Docs Index](./docs/README.md)

## Optional: Run Prolog Standalone

If you have SWI-Prolog installed:

```bash
# Interactive terminal prototype
swipl -s spirit_labyrinth.pl -g play

# Run PLUnit tests
swipl -s spirit_labyrinth.pl -g "run_tests, halt."
```

## Controls (Gameplay)

- **Mouse / Click**: Inspect hotspots, move between areas, interact with objects
- **Inventory**: Select/use collected items for puzzles
- **Spacebar**: Pump valve during the garage mini-game
- **Esc / Pause UI**: Open pause/settings

## Notes

- This repository includes large media assets (images/audio/models) for the full game experience.
- For development issues, run `npm run lint` first to catch TypeScript errors.

---

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:29543e,50:112319,100:020504&height=120&section=footer" alt="Animated footer" width="100%" />

**Built with React + TypeScript + Prolog**  
[<img src="https://img.shields.io/badge/GitHub-Repository-181717?style=flat-square&logo=github&logoColor=white" alt="GitHub" />](https://github.com/AungPyaeSoneUCS/TheHostelGame)

</div>
