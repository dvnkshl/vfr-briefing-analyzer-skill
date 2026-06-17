# VFR briefing analyzer

### This isn't perfect and I whipped it up in less than a day, so feel free to tweak on it, work on it, or add to it. 

A Claude skill for VFR pilots that turns a flight briefing into a turbulence and wind hazard analysis with concrete altitude and routing recommendations — and teaches you the aerodynamics behind the call as it goes.

## What it does

Hand Claude a flight briefing — NAV CANADA CFPS PDF, ForeFlight cross-section, METAR/TAF/FD data, or just a described route — and ask about what to expect. The skill:

- Decodes the wind profile at relevant altitudes
- Identifies the four ingredients for mountain wave (cross-ridge wind ≥15 kt, increasing with altitude, stable atmosphere)
- Computes the **lapse rate and stability** from briefing temperatures, identifies inversions, classifies the convective day
- Maps the route against the terrain to find lee-side rotor zones, valley/inlet flow, hydraulic jumps, downslope windstorms, and gap winds
- Handles **day vs. night** — flow reversals, intensifying outflow, surface decoupling, and the visual cues you lose after dark
- Recommends a safer altitude with the ridge clearance math behind it
- Suggests alternate routings when terrain or weather make the planned route untenable
- Identifies the ATC unit and frequency to coordinate the climb
- Surfaces NOTAMs that affect the plan
- **Fetches live data** from free sources (FAA Aviation Weather Center, Open-Meteo) when the briefing is incomplete or stale
- **Generates Wind Vector links** (`windvector.app`) for 3D visualization of the route's wind structure
- **Produces PDFs** — a two-page kneeboard card for the cockpit, or a long-form study reference for the iPad

## How it answers

Output is delivered in **layers**, expanding only when you ask:

1. **One-line verdict** + the rough zones along the route
2. **Altitude recommendation** + alternate routing if needed
3. **Frequencies and operational plan** (ATC, NOTAMs, diversions)
4. **Aerodynamic explanation** — why this is happening, with diagrams (instructor mode)
5. **The numbers** — pressure gradients, ridge wind components, stability arguments

If you want the quick answer, you get the quick answer. If you want to understand the aerodynamics, pull on the thread.

## Instructor mode

When you ask "why," "explain," or "teach me" — the skill switches to instructor mode and pairs every recommendation with the reasoning behind it:

1. The recommendation
2. The phenomenon (e.g., "rotor turbulence below a trapped lee wave")
3. Why it forms here (the four ingredients, applied to your route)
4. What you'd feel if you didn't avoid it
5. The escape if you find yourself in it
6. The signal for next time — what to look for in tomorrow's briefing

The goal is that after a few flights with the skill in instructor mode, you can do steps 2-6 yourself. The skill becomes a verification tool, not a dependency.

## Visuals

The skill picks the right level of spatial fidelity for the question:

- **Schematic SVG diagrams** for explaining mechanisms (wave + rotor cross-section, day vs. night flow reversal)
- **Plan-view route maps** with annotated hazard zones grounded on real geography
- **Annotated overlay** when you upload an actual chart, sectional, or VFR top-down photo — the skill identifies what's visible and ties it to the analysis

## PDF outputs

Two kinds, on request:

**Kneeboard card** — two pages, sized for a kneeboard. Page 1: verdict, recommended altitude, hazard segments, wind summary. Page 2: frequencies, diversions, critical NOTAMs, emergency outs. Designed to be readable in turbulence under red lighting.

**Long-form reference** — multi-page study document with executive summary, segment-by-segment analysis, full instructor-mode aerodynamics with embedded diagrams, day/night picture, pre-flight check items, full diversion table, and source references. For the iPad and post-flight review.

## What it isn't

This is **decision support, not a go/no-go authority.** The pilot remains responsible for the flight. The skill will tell you when the data suggests the conditions are beyond reasonable VFR limits, but the call is yours.

For night flying specifically, the skill is more conservative — it knows the visual cues you've lost after dark, the diversion options that disappear, and the way some hazards (drainage flows, synoptic outflow, mountain wave under the nocturnal inversion) actively get worse at night.

## Coverage

Regional knowledge for:

- **British Columbia coast** — Howe Sound, Sechelt, Strait of Georgia, Fraser Valley, Whistler corridor, including Squamish winds, Qualicum gap winds, the Pam Rocks hydraulic jump
- **Canadian Rockies** — Chinook, lee waves, mountain pass winds
- **US Pacific Northwest** — Cascades, Columbia River Gorge, Puget Sound Convergence Zone
- **California** — Sierra wave, Owens Valley, Santa Ana, Tehachapi
- **European Alps** — Foehn, Mistral, Bora, Tramontana
- **Generic terrain** — universal principles applied to any region not specifically listed

## Installation

**Requirements:** Claude Pro, Max, Team, or Enterprise plan with Code execution enabled (Settings → Capabilities).

1. Download the `vfr-briefing-analyzer.skill` file from this repo
2. Go to claude.ai → Settings → Features → Skills
3. Click **Upload skill** and select the file
4. Toggle it on — Claude will load it automatically when relevant

## Sharing

Free to share. Built by a VFR pilot for VFR pilots. If the skill helps you understand something or avoid a bad ride, pay it forward.

## Files

```
vfr-briefing-analyzer/
├── SKILL.md                              The main skill file
├── README.md                             This file
├── wind_phenomena.md                     Catalog of terrain-induced wind phenomena
├── regional_wind_regimes.md              Region-specific wind patterns
├── briefing_formats.md                   How to read FD, METAR, TAF, GFA, NOTAMs
├── altitude_decision.md                  Ridge clearance, oxygen, ATC coordination
├── diurnal_and_night.md                  Day vs. night, flow reversals, night safety
├── thermals_and_inversions.md            Lapse rate, stability, convective days, inversion detection
├── data_sources.md                       Free aviation data APIs, Wind Vector link building
└── pdf_generation.md                     Implementation guide for kneeboard & reference PDFs
```

The reference files are loaded on demand — Claude pulls in only what it needs for your specific question, keeping the conversation fast.