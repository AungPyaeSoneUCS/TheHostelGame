<div align="center">

# Docs Index

**The Hostel (Hostel 1998) - Technical Documentation**

[![GitHub](https://img.shields.io/badge/GitHub-Repo-181717?logo=github&logoColor=white)](https://github.com/AungPyaeSoneUCS/TheHostelGame)
[![Docs](https://img.shields.io/badge/Docs-Project-29543e)](./PROJECT_DOCUMENTATION.md)
[![Design](https://img.shields.io/badge/Design-System-447d60)](./DESIGN_SYSTEM.md)

</div>

---

## Overview

This folder contains the project's engineering notes, design system rules, phase plans, and technical references.

## Quick Links

| Document | Purpose |
|---|---|
| [PROJECT_DOCUMENTATION.md](./PROJECT_DOCUMENTATION.md) | Project description, objectives, and summary |
| [DESIGN_SYSTEM.md](./DESIGN_SYSTEM.md) | Typography, color, UI rules, and visual standards |
| [CO_AUTHORING.md](./CO_AUTHORING.md) | Crediting collaborators with `Co-authored-by` trailers |
| [PHASE_1_VITALS_AND_CHARACTER_SYSTEM.md](./PHASE_1_VITALS_AND_CHARACTER_SYSTEM.md) | Dual vitals and character system plan |
| [PHASE_2_GARAGE_SPATIAL_MAPPING.md](./PHASE_2_GARAGE_SPATIAL_MAPPING.md) | Garage spatial mapping and interaction fixes |
| [PHASE_3_NAT_INTERROGATION_SESSIONS.md](./PHASE_3_NAT_INTERROGATION_SESSIONS.md) | Guardian Nat interrogation design |
| [PHASE_4_ANIMATIONS_AND_INTERACTIONS.md](./PHASE_4_ANIMATIONS_AND_INTERACTIONS.md) | Animation and interaction polish plan |
| [THREEJS_MODEL_LAG_RESEARCH.md](./THREEJS_MODEL_LAG_RESEARCH.md) | 3D/model performance notes |
| [3D_ART_AND_WEATHERING_RULES.md](./3D_ART_AND_WEATHERING_RULES.md) | 3D art/weathering guidelines |
| [ui_ux_design_rules.md](./ui_ux_design_rules.md) | UI/UX rules and constraints |

## Project Structure (High Level)

```text
TheHostel/
├── src/                 # App source (UI, engine, scenes, store, data)
├── public/              # Static assets (images, audio, models, fonts)
├── docs/                # Technical/design documentation
├── lore/                # Story bible and narrative reference
├── spirit_labyrinth.pl  # Prolog logic/rules
└── README.md            # Main project entry
```

## Core Development Rules (Summary)

1. **Burmese typography**: use `Aka08` (`font-burmese`) and keep Burmese line-height readable.
2. **Duo-tone palette**: obsidian/verdigris baseline + limited accent colors for specific states.
3. **No AI-slop / no emojis in game UI**: use `lucide-react` icons and bracketed labels where needed.
4. **Thought engine style**: use the borderless floating thought presentation (`ThoughtLine.tsx`).

## Feature Phases

| Phase | Module | Branch | Spec | Status |
| :---: | :--- | :--- | :--- | :--- |
| 0 | Design System & Typography | `main` | [DESIGN_SYSTEM.md](./DESIGN_SYSTEM.md) | Merged |
| 1 | Dual Vitals & Character System | `feature/dual-vitals-character-system` | [PHASE_1_VITALS_AND_CHARACTER_SYSTEM.md](./PHASE_1_VITALS_AND_CHARACTER_SYSTEM.md) | Planned |
| 2 | Garage Spatial Mapping | `feature/garage-spatial-mapping` | [PHASE_2_GARAGE_SPATIAL_MAPPING.md](./PHASE_2_GARAGE_SPATIAL_MAPPING.md) | Planned |
| 3 | Guardian Nat Sessions Overhaul | `feature/nat-interrogation-sessions` | [PHASE_3_NAT_INTERROGATION_SESSIONS.md](./PHASE_3_NAT_INTERROGATION_SESSIONS.md) | Planned |
| 4 | Cinematic Animations & Polish | `feature/cinematic-animations` | [PHASE_4_ANIMATIONS_AND_INTERACTIONS.md](./PHASE_4_ANIMATIONS_AND_INTERACTIONS.md) | Planned |

## PR Checklist

- [ ] `npm run lint` passes (`tsc --noEmit`)
- [ ] `npm run build` passes
- [ ] No emoji characters in new UI/code strings
- [ ] Burmese text renders with `Aka08`
- [ ] Existing puzzle IDs/combinations/Prolog rules remain intact

---

<div align="center">

[Back to Main README](../README.md) • [GitHub](https://github.com/AungPyaeSoneUCS/TheHostelGame)

</div>
