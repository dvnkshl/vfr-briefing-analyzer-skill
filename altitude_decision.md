# Altitude decision reference

The altitude recommendation is the most consequential output of this skill. Get it right.

## The core ridge-clearance rule

**Highest ridge along the route + 1000 ft minimum, +2000 ft preferred, started at least 3 nm before the ridge crossing.**

This is the FAA-recommended buffer (Transport Canada is more conservative, suggesting "well above"). The +1000 ft is a hard minimum for any cross-ridge flight in light to moderate winds. In strong cross-ridge winds (>25 kt at ridge height), use +2000 ft or higher — the wave amplitude scales with wind speed, and the rotor extends higher into the lee.

The "3 nm before" matters because rotor turbulence often extends *upwind* of the ridge as well as downwind, particularly when the lee rotor reaches sufficient amplitude to interact with the windward flow. Climb early.

## How to find the highest ridge

Don't guess. Use:

- The cross-section chart (terrain silhouette is plotted)
- The VNC or sectional chart for the route
- ForeFlight or similar EFB terrain elevation tool
- Spot-check known peaks: Mount Strachan in Cypress (4,714 ft), Mount Garibaldi (8,786 ft), Crown Mountain (4,944 ft) for the BC south coast; service ceiling references for any mountain region

If the highest ridge is significantly higher than the planned cruise — e.g., a Cessna 172 with 12,500 ft service ceiling crossing 8,000 ft ridges — note that the +2000 buffer brings you near service ceiling, which means reduced climb performance, longer climbs, and less margin for downdrafts. The pilot may need to choose a different route.

## Sanity checks against the recommended altitude

### Service ceiling and density altitude

A loaded C172 at gross weight on a hot day struggles above 10,000 ft DA. A C152 worse. Recommendations >10,000 ft for these aircraft assume cool conditions and reasonable load. Caveat in your output if the aircraft type is known; ask if not stated.

### Oxygen requirements

**Canada (CARs 605.32):** Oxygen required for crew above 13,000 ft cabin pressure altitude, and below 13,000 ft if the time above 10,000 ft exceeds 30 minutes.

**US (FAR 91.211):** Oxygen required for crew above 12,500 ft after 30 minutes; required continuously above 14,000 ft; passengers must have available above 15,000 ft.

For practical VFR flying, the soft ceiling for unsupplemented flight is around 10,000-12,500 ft. Recommendations above this need to flag the oxygen issue.

### Cloud bases and freezing level

Climb only works if there's room beneath the cloud base, and you can't climb into icing.

- **Cloud bases** from the GFA or TAF — if BKN/OVC layer is at 5,500 ft and you need 6,500 ft to clear ridges, the route is not flyable VFR. Check for a higher VFR-on-top option only if the pilot is rated and equipped.
- **Freezing level** from the GFA or FD temps — climbing into below-freezing temperatures in cloud, even briefly, is icing. Stay below the freezing level if there's any chance of cloud at altitude. In summer this is rarely a constraint; in winter, often the binding constraint.

### Class C/D/B floors and IFR airway altitudes

Climbing through controlled airspace requires coordination. Common Canadian floors:

- **Class C (around YVR, YYZ, etc.)** — varies by sector, often 2,500-4,500 ft AGL outside the immediate terminal. VFR transit requires ATC clearance and a transponder code.
- **Class D (towered airports)** — surface to 3,000 ft AGL typically. Requires two-way communication.
- **Class E (controlled, no clearance required for VFR)** — most enroute airspace above the LAA boundary.

US equivalents:
- **Class B** (around major airports) — VFR clearance required, "Cleared into the Bravo"
- **Class C** — two-way comm required
- **Class D** — two-way comm required at towered airports

If the recommended altitude takes the flight into Class B/C, identify the controlling unit and note that the pilot needs to call before climbing.

### Minimum IFR altitudes

If the recommended VFR altitude conflicts with the published MEA on a nearby airway, mention it — IFR traffic may be at the same altitude. Flight following from terminal/center will deconflict but it's worth knowing.

### VFR cruising altitude rule

Above 3,000 ft AGL in cruise, VFR pilots should fly hemispheric altitudes:
- **Magnetic track 0-179°:** odd thousands + 500 (3,500, 5,500, 7,500, 9,500...)
- **Magnetic track 180-359°:** even thousands + 500 (4,500, 6,500, 8,500, 10,500...)

Match the recommendation to a legal VFR altitude. "5,500" or "6,500" not "6,000."

## Routing changes that work

The right reroute depends on the phenomenon:

### Lee-side rotor / mountain wave

- **Climb above the ridge.** First option, almost always available.
- **Cross at a 45° angle to the ridge** rather than perpendicular — turns a vertical descent into a glide, gives you more room to recover.
- **Use a lower pass** if the gap is well below ridge height *and* the wind is not strongly channeled through it.
- **Detour around the upwind end** of the range — long but smooth.

### Channelled flow / fjord outflow

- **Fly above the outflow layer.** Outflow layers in BC fjords are typically 500-2000 m deep. 5,000+ ft AGL usually clears it.
- **Avoid the inlet mouth** — that's where the flow accelerates and any hydraulic jump occurs.
- **Time the flight** — diurnal outflow weakens after sunrise. Synoptic outflow may persist for days.

### Downslope windstorm at destination

- **Don't fly into the lee-side airport** during an active downslope event. There's no good altitude solution — the wind comes all the way to the ground at the airport.
- **Divert** to a windward-side airport or wait for the synoptic flow to relax.

### Sea breeze / inflow

- **Generally not a hazard** at typical VFR altitudes, but climbing above the inflow layer (1,500 m / 5,000 ft) gets you out of any convergence-line cloud.
- **Time of day** — fly early or late if the afternoon inflow is producing convective turbulence over the heated terrain.

## ATC coordination playbook

For a VFR climb into controlled airspace en-route:

1. **Identify the controlling unit** from the VTA / sectional. For Vancouver area: Vancouver Terminal on 127.45 (north sector) or 127.65 (south sector); for Toronto, Toronto Terminal; etc.
2. **Call before you need the altitude.** A 10-15 minute lead time is courteous and gives you the squawk code before you're fighting weather.
3. **What to say** — "Vancouver Terminal, [callsign], VFR, [position], [altitude], request VFR transit through your airspace at [requested altitude] for turbulence avoidance." They'll give you a squawk and either clear you or vector you.
4. **If denied** — say "unable, request vectors for diversion" or work the problem with them. They'd rather help you than have an incident in their airspace.

For non-towered fields:
- Use the published common traffic frequency
- Self-announce position and intentions
- Listen for traffic on the same route

## What to put in the recommendation

A complete altitude recommendation includes:

1. **The number** — one specific altitude (or a range if the constraints are tight)
2. **The reason** — "to clear the Caren Range with 1,500 ft buffer in 25 kt cross-ridge wind"
3. **The constraint check** — "below freezing level (8,000 ft today), well clear of BKN230"
4. **The coordination** — "call Vancouver Terminal 127.45 before climbing above 2,500"
5. **The fallback** — "if cleared to 6,500 not available, 4,500 is acceptable but plan for moderate turbulence"

Avoid the trap of over-precision. "Climb to 6,500" is more useful than "Climb to 6,247 ft based on the rotor depth model." The data doesn't support that precision and the pilot can't fly it anyway.
