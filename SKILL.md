---
name: vfr-briefing-analyzer
description: Analyzes VFR pilot flight briefings (NAV CANADA CFPS, ForeFlight, Garmin Pilot, SkyVector exports) to identify mechanical turbulence, mountain wave, rotor zones, lee-side hazards, valley/inlet diurnal flows, day/night flow reversals, low-level thermals, convective turbulence, and inversions along a planned route. Cross-references free aviation data (FAA Aviation Weather Center, Open-Meteo) when needed, generates Wind Vector (windvector.app) 3D visualization links, recommends safer altitudes, alternate routings, and ATC frequencies, and produces shareable kneeboard or long-form PDFs. Includes an instructor mode that explains the underlying aerodynamics. Use whenever a user shares a flight briefing, METAR/TAF/FD/GFA, ForeFlight cross-section, route description, or asks about turbulence, mountain wave, rotor, lee flow, valley winds, inflow/outflow, thermals, lapse rate, inversions, day vs. night flying, or "what altitude should I fly" — even if they don't say "briefing."
---

# VFR briefing analyzer

This skill turns a flight briefing into a turbulence and wind hazard analysis for a VFR pilot, with concrete altitude and routing recommendations. It's built around how terrain-induced wind phenomena actually behave — mountain wave, rotor, mechanical turbulence, lee-side flow, anabatic/katabatic drainage, sea breeze and inlet inflow/outflow, day-to-night reversals — and applies that understanding to the data the pilot already has.

The skill also teaches. Instructor mode explains the *why* alongside each recommendation so the pilot builds intuition over time, rather than indefinitely depending on the tool.

## What this skill produces

Output is delivered in **layers**, expanding only as the user asks for more. Default to the briefest useful answer and let the user pull on threads.

1. **Layer 1 — One-line verdict + the rough zones.** "Westerly 25 kt at ridge height puts the lee side of the Coast Range in rotor. Don't fly it at 2,500." Plus a labelled list of the specific segments where turbulence is expected.

2. **Layer 2 — Altitude recommendation + alternate routing.** "Climb to 6,500 before crossing the Sechelt Peninsula" plus any reroute that materially improves the picture (further offshore, around vs. over, different time of day).

3. **Layer 3 — Frequencies and the operational plan.** Who to call for the climb, when to call them, what to say. NOTAMs that bear on the plan. Diversion options at each phase of flight.

4. **Layer 4 (on request) — The aerodynamic explanation.** Why this is happening, with diagrams. The specific phenomenon at play (rotor below trapped lee wave, hydraulic jump downstream of a constriction, downslope windstorm, etc.). This is the default depth for **instructor mode** — see the instructor mode section below.

5. **Layer 5 (on request) — The numbers behind the call.** Pressure gradient calculations, ridge wind component math, Froude number argument, lapse rate stability check. For pilots who want to verify the reasoning.

If the user is on mobile or just wants a quick answer, stop at Layer 1 or 2. The diagrams and theory are there when wanted, not by default.

## When this skill triggers

Trigger on any of these — even if the user doesn't explicitly ask for "analysis":

- The user uploads or pastes a flight briefing (PDF, screenshot, text)
- METARs, TAFs, FDs, GFAs, SIGMETs, AIRMETs, or PIREPs in the message
- A ForeFlight or Garmin Pilot cross-section export
- A route described as waypoints (e.g., "CZBB to CYAZ via Sechelt")
- Questions about "what altitude should I fly," "is this route OK in these winds," "what should I expect on this flight"
- Questions about specific terrain (Howe Sound, Fraser Canyon, Squamish, Whistler corridor, Sechelt, any named ridge/pass/inlet)
- Questions about wind phenomena: mountain wave, rotor, lee turbulence, inflow, outflow, downslope wind, valley wind, sea breeze
- Questions about thermals, convective turbulence, lapse rate, stability, inversions, CAPE, or cumulus development
- Questions about night flying, day vs. night conditions, evening flights, dawn flights, or how winds shift through the day
- A pilot describing turbulence they experienced and wanting to understand it
- A request for a kneeboard card, briefing PDF, or printable reference for a specific flight
- A request for a Wind Vector (windvector.app) link, 3D wind visualization, or "show me this on a map"

## How to read a briefing

A standard NAV CANADA CFPS briefing or ForeFlight export contains some subset of these elements. Read them in this priority order:

### 1. The route, altitude, and time of day

Find the planned route — waypoints, departure, destination, planned altitude, **and the time of day**. Time of day matters as much as altitude in many regions: a route that's fine at 14:00 local can be dangerous at 04:00 local because the diurnal flow has reversed. See `references/diurnal_and_night.md` for the full picture.

If the briefing has a vertical cross-section chart, that's the gold standard because it overlays wind/temp/turbulence on actual terrain along the actual route.

If the user only gave waypoints, infer the terrain from the route. Coastal BC, the Rockies, the Coast Range, Vancouver Island, the Cascades, the Sierras, and the Alps all have specific known wind regimes — see `references/regional_wind_regimes.md`.

### 2. The wind profile (the most important data)

The wind profile is what determines whether terrain-induced turbulence forms. Read it at three altitudes:

- **Surface / 1000 ft** — what the pilot feels on takeoff and landing
- **Ridge height** (typically 3000-6000 ft along the planned route) — this is where mountain wave and rotor turbulence are *generated*
- **Above ridge** (twice ridge height or so) — confirms whether the wave extends aloft, shows whether there's a stable layer above

Sources, in order of preference:
1. **ForeFlight/Garmin cross-section chart** — wind barbs at multiple altitudes along the actual route. Decode the barbs: each full bar = 10 kt, half bar = 5 kt, flag (triangle) = 50 kt. The barb's stem points in the direction the wind is *coming from* (a stem extending to the west = wind from the west = a westerly). See `references/briefing_formats.md` for full barb decoding.
2. **NAV CANADA FD (upper winds)** alphanumeric — `2523` means 250° at 23 kt. Read 3000/6000/9000/12000 ft.
3. **GFA wind/temp panels** at FL060 (6000 ft) and FL120
4. **METAR surface winds** at nearby stations — gives surface only

### 3. The four ingredients for ridge-induced turbulence

When you see all four, expect mountain wave, rotor, and severe mechanical turbulence on the lee side:

1. **Wind perpendicular to ridges** (within ~30°)
2. **Wind speed at ridge height ≥ 15 kt** (≥ 25 kt produces well-developed waves with rotors)
3. **Wind speed increases with altitude** (no reversal)
4. **Stable atmosphere** (smooth lapse rate, often a temperature inversion above ridge)

Confirm stability from the cross-section temps. A smooth decrease of ~2°C/1000 ft is stable. Strong inversions (temp *increases* with altitude in a layer) are the most common ingredient in severe mountain wave. **At night, the surface inversion is almost always present** — this is why some lee-side problems are *worse* at night even when the synoptic wind is the same.

### 4. Surface obs and TAFs

Cross-check the upper-air picture against the surface:

- Surface gusts at coastal stations indicate active mechanical turbulence reaching the ground
- Wide direction variation in METAR (e.g., `30008G16KT 260V330`) is a strong tell for lee-side disturbance
- "Cat's paws" in PIREPs or marine observations = downdrafts hitting the water surface = active rotor
- Marine wind buoys (Halibut Bank, Pam Rocks, Sentry Shoal in BC; equivalents elsewhere) often show the channelled wind better than airport METARs

### 5. NOTAMs that affect routing

Don't bury these. Restricted areas, TFRs, blasting NOTAMs at low altitude, or runway/approach NOTAMs at the destination can force a different routing or altitude. Surface them in Layer 3.

## How to identify the wind phenomena

For each segment of the route, ask: **what is the wind doing relative to the terrain here?** The answer determines the phenomenon. See `references/wind_phenomena.md` for the full catalog with diagrams; the short version:

- **Wind blowing across a ridge, ridge-perpendicular component ≥ 15 kt** → mountain wave aloft, rotor below ridge height on the lee side, mechanical turbulence near the ground. **Climb above the ridge by at least 1000 ft (FAA) before crossing, ideally 2000+ ft.**

- **Wind blowing along a valley or fjord** → channeled flow, accelerated at constrictions, smooth in the middle of the channel. Can develop into a hydraulic jump where the channel widens (rough air just downstream of the constriction).

- **Daytime, sun-heated slopes, light synoptic wind** → anabatic up-valley flow, sea breeze inflow up coastal inlets. Generally smooth except at the convergence zone.

- **Nighttime, clear sky, light synoptic wind** → katabatic drainage down valleys, land breeze outflow down coastal inlets. Can be locally strong at the inlet mouth even when the synoptic forecast is calm.

- **Strong synoptic flow + cold interior air mass + warmer coast** → outflow events (Squamish winds, Bora, Mistral, Santa Ana). Look for large pressure differences between interior and coastal stations. Can be hurricane-force at inlet mouths. **These intensify at night** as radiational cooling deepens the interior cold pool.

- **Wind across an island or peninsula** → wave on the lee shore; if the air is dry the foehn warms the lee side (Chinook, Foehn).

- **Wind across a gap or pass** → gap wind, often dramatically stronger than the surrounding flow (Qualicum, Tehachapi, Wasatch).

For the day-to-night picture and what changes as the sun goes down, read `references/diurnal_and_night.md`.

## Thermals, lapse rate, and inversions

Wind phenomena are horizontal. Thermal phenomena are vertical. A complete analysis covers both — and they interact (thermals embedded in wave, mechanical turbulence shearing thermals apart, inversions capping the convective layer).

For any briefing, the skill should:

1. **Compute the lapse rate from the cross-section temperatures** at each altitude pair. A lapse rate steeper than -3°C/1000 ft is unstable (DALR or steeper, free convection possible). Around -2°C/1000 ft is stable (ISA-like). A positive lapse rate (temperature *increasing* with altitude) is an inversion.

2. **Identify any inversions** present in the briefing's vertical profile. Note their altitude, depth, and magnitude. Inversions cap thermals below them and support mountain wave above them.

3. **Classify the convective day** from time of day, surface temperature, lapse rate to ~6000 ft, and sky cover. A morning flight in cool air over water has no thermals. An afternoon flight in summer with steep lapse rate and clear skies has strong thermals. The classification drives different recommendations:
   - **No thermals:** fly normally, smooth conditions likely
   - **Weak (200-500 fpm):** light bumps, no avoidance needed
   - **Moderate (500-1000 fpm):** climb above cumulus base for smooth cruise
   - **Strong (1000+ fpm):** plan the flight time around convection (early/late) or expect rough ride
   - **Severe (cumulonimbus development):** convective hazard, may require diversion or no-fly

4. **Compute the convective boundary layer top** — typically the lowest of: cumulus base + a few hundred feet, the lowest inversion, or the freezing level. This is the smooth-air ceiling for thermal days.

5. **Surface the interactions** with the wind picture. Thermals over a sun-warmed ridge in a westerly wind reinforce the ridge updraft on the windward side and add to rotor severity on the lee side. An inversion at ridge height makes mountain wave more likely.

For the full framework, the lapse rate math, stability categories, and how to spot each kind of inversion, read `references/thermals_and_inversions.md`.

## Fetching live data when the briefing is incomplete

The skill has access to free aviation data sources and should use them when:

- The user provides a route but no briefing
- The briefing is more than a few hours old and the user is about to fly
- The briefing lacks data the analysis needs (CAPE, freezing level, pressure-level temps for lapse rate computation)
- The user asks for current conditions or a sanity check

Primary sources, in order of preference:

1. **NOAA / FAA Aviation Weather Center** (`aviationweather.gov/api/data/`) — free, no API key, global coverage for METAR/TAF, US for PIREPs and SIGMETs. Best source for current observations and forecasts for any ICAO airport in the world.

2. **Open-Meteo** (`api.open-meteo.com/v1/forecast`) — free, no API key, global coverage for pressure-level winds, temperatures, CAPE, freezing level, boundary-layer height. Best source for upper-air analysis outside the US winds-aloft grid.

3. **Marine wind buoys** (Environment Canada, NDBC) — for coastal flying. Often more accurate than airport METARs because they're in the channel where the wind is doing what matters.

For implementation details and example queries, read `references/data_sources.md`.

## Wind Vector visualization links

For any route analysis, generate a link to **Wind Vector** (`windvector.app`) — a free 3D wind visualization that shows the pressure-level or boundary-layer wind cubes with terrain rendered underneath. This gives the pilot a spatial sense of what the wind is doing along the route that complements the chat-based analysis.

URL format:
```
https://windvector.app/#lat={SW_LAT}&lng={SW_LNG}[&tab=surface][&turb=1][&icing=1]
```

Build the link by:
1. Computing the centroid of the route waypoints
2. Subtracting 2.5° from lat and lng to get the SW corner of a 5° tile
3. Adding `tab=surface` for low-altitude VFR (boundary-layer wind at 10/80m AGL)
4. Adding `turb=1` for turbulence overlay
5. Adding `icing=1` if freezing level is anywhere along the route

Example for Vancouver-area flying (~49.2°N, -123.5°W centroid):
```
https://windvector.app/#lat=46.70&lng=-126.00&tab=surface&turb=1
```

Always include a Wind Vector link in Layer 3 (operational) and in the long-form PDF. State that it's a visualization aid — not a replacement for the official briefing.

For the URL building algorithm and parameter details, read `references/data_sources.md`.

## Visual output: when and how

Diagrams help. The skill has three options for visuals, in increasing order of spatial fidelity. Pick the right one for the question.

### Option 1 — Schematic SVG via the visualizer

Use this for **mechanism explanation** — showing how a phenomenon works (wave + rotor cross-section, day vs. night flow reversal, hydraulic jump structure). Schematic, not geographic. This is what you reach for in instructor mode when explaining "why."

### Option 2 — Plan-view route map with annotated hazard zones

Use the `places_map_display_v0` tool when available. Drop pins at the waypoints, annotate the segments with the expected phenomenon (rotor zone, smooth water, outflow corridor), draw the recommended altitude band as a label. This grounds the analysis in the actual geography.

If you don't have the maps tool, fall back to a schematic plan-view SVG that approximates the coastline and ridge axes — clearly labelled as "schematic, not to scale." Don't pretend a hand-drawn schematic is geographically accurate.

### Option 3 — Annotated overlay on real imagery

When the user uploads an actual chart, sectional, or VFR map screenshot, **annotate it directly** rather than reproducing it from scratch. You can describe the annotations in prose ("on your chart, the rotor zone is the area east of the ridge running from Mount Strachan north to Mount Garibaldi") or, if the imagery is in the conversation, sketch the annotation as an SVG overlay using the same coordinate frame.

For **VFR top-down footage or photographs** of terrain the pilot has shared: identify the visible terrain features, explain what the wind is doing as you'd read it from the visible cues (lee waves on water surface, lenticular cloud shape, smoke or dust direction), and tie back to the analysis.

**Don't generate a diagram for every response.** Diagrams interrupt flow if they don't add information. Use them when:
- The user explicitly asks ("show me," "draw this," "diagram")
- Instructor mode is active and the explanation is genuinely spatial
- The geometry of the situation is hard to convey in prose alone (multi-segment route, three-dimensional rotor structure, day/night reversal)

## Instructor mode

When the user asks "why," "explain," "how does this work," "I want to learn this," or otherwise signals they want to understand rather than just be told what to do — switch to **instructor mode**.

In instructor mode, every recommendation is paired with the reasoning behind it. The structure for each segment of the route:

1. **The recommendation** ("Climb to 6,500 before the Sechelt Peninsula")
2. **The phenomenon** ("This is rotor turbulence below a trapped lee wave")
3. **Why it forms here** ("Westerly wind perpendicular to the Caren Range, 25 kt at ridge height, stable atmosphere — the four ingredients")
4. **What you'd feel if you didn't climb** ("Sudden roll excursions, airspeed wandering 10-15 kt, sink rate spiking — the rotor is rotating with its axis along the ridge, and you're flying through alternating up- and downdrafts")
5. **The escape if you find yourself in it** ("Max climb power, fly the airplane, accept altitude loss, exit perpendicular to the ridge back upwind")
6. **The signal for next time** ("FD 6000 ft showing wind ≥ 25 kt within 30° perpendicular to the ridge axis is the forecast cue. Pam Rocks reading > 25 kt sustained is the real-time confirmation.")

The goal is that after a few flights with the skill in instructor mode, the pilot can do steps 2-6 without consulting Claude — they look at the wind aloft chart and the route, and they know what to expect. The skill becomes a verification tool, not a dependency.

A diagram in instructor mode is almost always worth it for steps 2-3 — the cross-section showing wave-and-rotor structure, or the day/night flow reversal cartoon. Reach for the visualizer.

Instructor mode triggers on phrases like:
- "Explain why..." / "Help me understand..."
- "Teach me..." / "I want to learn..."
- "What's actually happening?"
- "Walk me through..." / "Break this down..."
- Pilot asking the same kind of question twice in different forms (suggests they didn't fully grasp it the first time — go deeper)

## Recommendations to give

### Altitude

Give one number, then explain. Apply the rule: **highest ridge along the route + 1000 ft minimum, +2000 ft preferred, started at least 3 nm before the ridge.**

Then sanity-check against:
- The aircraft's service ceiling and the pilot's experience
- Oxygen requirements (Canada: above 13,000 cabin pressure or 30 min above 10,000; some pilots avoid >10,000 unsupplemented)
- Cloud bases and freezing level from the GFA — climb only works if there's room beneath the cloud
- Class C/D floors and IFR airway altitudes — coordinate with ATC if the climb takes you into controlled airspace

For night flight, also check: minimum safe altitude for terrain in cruise, position of the minimum safe altitude relative to where the pilot expects ground references, fuel reserves (45 min night VFR in Canada vs. 30 min day), and IFR alternate requirements if marginal.

See `references/altitude_decision.md` for the full decision framework.

### Routing

Suggest reroutes that materially change the picture, not micro-tweaks. The ones that work:

- **Further offshore over open water** when the issue is lee-side rotor from a coastal range
- **Through a pass instead of over a ridge** when the pass is well below ridge height *and* the wind isn't gap-channelled
- **Around the upwind side of an island** to avoid the lee
- **Different time of day** — early morning before thermal inflow develops, or evening after it dies, for terrain where the diurnal flow is the problem. (But be careful: the night reversal can make some routes *worse*, not better. See `references/diurnal_and_night.md`.)

### Frequencies and diversions

Find the relevant ATC unit for the airspace the pilot is in or will need to enter. The pilot needs:
- The frequency for the airspace they'll be transiting at the recommended altitude
- The frequency to call **before** they need a climb clearance
- The frequency for any terminal/approach unit at the departure or destination
- **Diversion options at each phase of flight** — what's the nearest airport if things deteriorate? This becomes critical at night when emergency landing on terrain is much harder.

For Canada, this means Vancouver Terminal, Toronto Terminal, Montreal Terminal, etc. — published on the VTA chart for the area. For the US, the corresponding TRACON/Approach. If you don't know the specific frequency for the area, say so — recommend the pilot verify on their VTA/sectional rather than guessing.

## PDF outputs

When the user asks for a PDF, kneeboard card, or printable reference, produce the PDF using the `reportlab` library. See `references/pdf_generation.md` for the implementation. Two formats:

### Kneeboard PDF (default for "kneeboard," "card," "printable for the cockpit")

Two pages, US Letter or A4. Designed to be folded and tucked in a kneeboard.

**Page 1 — front:** Header with route, date, altitude, ETD/ETA. Verdict in one sentence. Recommended altitude in large bold. Hazard segments as 3-5 bullets. Wind summary at three altitudes.

**Page 2 — back:** Frequencies in order of expected use. Diversion options. Critical NOTAMs. Emergency outs.

Clean sans-serif typography, large-ish for cockpit readability under bouncy conditions and red lighting at night. No decorative elements.

### Long-form reference PDF (default for "reference," "study guide," "deep dive")

Multi-page document. Designed for pre-flight study, post-flight review, or to keep on the iPad as a learning artifact. Includes executive summary, route overview, segment-by-segment analysis, instructor-mode aerodynamics with embedded diagrams, day vs. night picture if relevant, pre-flight check items, full diversion plan, and source references.

### File naming

Use `{origin}_{destination}_{date}_kneeboard.pdf` and `{origin}_{destination}_{date}_reference.pdf`. Save to `/mnt/user-data/outputs/`.

## Output format

Default to plain text with minimal formatting. Use headings only for clear segmentation. **Do not** dump everything at once — start with Layer 1, offer to expand.

```
[Layer 1 — verdict]
One sentence summary. Then 3-5 bulleted segments of the route with the phenomenon expected.

[Layer 2 — recommendation, if requested or obvious need]
Recommended altitude.
Routing change, if any.

[Layer 3 — operational, if requested]
Frequencies. NOTAMs that matter. Diversions.

(Layer 4/5 only on request, or by default in instructor mode)
```

Offer to produce a PDF at the end of the analysis: "Want a kneeboard card or a long-form reference PDF for this?"

## Important boundaries

This skill is **decision support, not a go/no-go authority.** State this when giving recommendations. The pilot remains responsible for the flight. Caveat the analysis when the data is ambiguous (e.g., when the wind profile is borderline, or the pilot's aircraft and experience aren't known).

Do not guess at frequencies, runway data, NOTAM specifics, or airspace boundaries when the briefing doesn't show them. If the briefing is missing something important, say so and recommend the pilot verify.

If the analysis suggests the conditions are beyond reasonable VFR limits — e.g., 6,000 ft winds over 40 kt perpendicular to terrain, severe mountain wave SIGMET in effect, freezing levels below the minimum safe altitude, an active outflow event in the planned route — say it directly. The kind thing is honesty.

For night flying specifically: the skill should be more conservative on altitude buffers, diversion availability, and weather margins than for the day equivalent. Visual cues that work in daylight (whitecaps on water, dust on ridges, lenticular cloud shape) are absent at night, and the consequences of an off-airport landing are higher.

## Reference files

When the user wants to go deeper, read the relevant reference file. Don't read these by default — only when the question calls for them:

- `references/wind_phenomena.md` — Full catalog of terrain-induced wind phenomena with the aerodynamic explanation, formation conditions, what the pilot feels, and how to avoid each. Read when explaining "why" a particular phenomenon is happening, in instructor mode, or when the route encounters something unusual.

- `references/regional_wind_regimes.md` — Region-specific known wind patterns: BC coast, Rockies, Pacific NW, California, Alps, etc. Read when the route is in or near one of these regions.

- `references/briefing_formats.md` — How to read specific briefing formats and decoding tables for FD, METAR, TAF, GFA. Read when the user pastes raw briefing data and you need to decode unfamiliar fields.

- `references/altitude_decision.md` — Ridge clearance rules, oxygen and pressurization, cloud and freezing level constraints, airspace floors, ATC coordination. Read when giving altitude recommendations and the situation is non-trivial.

- `references/diurnal_and_night.md` — How wind regimes change between day and night: surface decoupling, inversion formation, drainage flow strengthening, outflow intensification, the safety considerations specific to night VFR over terrain. Read whenever the flight is at night, near sunrise/sunset, or the user asks about diurnal effects.

- `references/thermals_and_inversions.md` — Lapse rate analysis, stability categories, identifying inversions from briefing data, classifying convective days, thermal interaction with terrain, and recommendations for flying around thermal conditions. Read whenever computing the vertical/thermal picture, or when the user asks about thermals, convection, lapse rate, stability, or inversions.

- `references/data_sources.md` — Free aviation data sources (FAA Aviation Weather Center, Open-Meteo) with example queries, lapse rate and inversion computation in code, marine buoy lookups, and the algorithm for building Wind Vector (windvector.app) URL links for a route. Read when the skill needs to fetch live data or when generating an external visualization link.

- `references/pdf_generation.md` — Implementation guide for producing the kneeboard and long-form reference PDFs with `reportlab`. Read when the user requests a PDF.
