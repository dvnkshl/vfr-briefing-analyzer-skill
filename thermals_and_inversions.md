# Thermals, convective turbulence, and inversions

This reference covers the *vertical* component of low-altitude turbulence — what the air is doing up and down rather than horizontally. Thermals, convective turbulence, and inversions are determined by the temperature profile of the atmosphere combined with surface heating. The skill should always check this picture alongside the wind picture.

## The lapse rate concept

The temperature of the atmosphere decreases with altitude. The rate at which it decreases is the **lapse rate**, expressed in °C per 1000 ft (or °C/km).

- **Standard atmosphere (ISA):** -2°C / 1000 ft (or -1.98°C/1000 ft to be exact, -6.5°C/km)
- **Dry adiabatic lapse rate (DALR):** -3°C / 1000 ft (-9.8°C/km). The rate at which an unsaturated parcel of air cools as it rises freely.
- **Saturated/moist adiabatic lapse rate (SALR):** ~-1.5°C / 1000 ft (-5°C/km, varies). The rate at which a saturated parcel cools — slower than DALR because condensation releases latent heat.

The relationship between the **environmental** lapse rate (what the atmosphere actually has) and the **adiabatic** lapse rates determines stability.

## Stability categories

| Environmental lapse rate | Stability | What happens to a rising parcel |
|---|---|---|
| Greater than DALR (-3°C/1000 ft) — i.e., temperature drops faster than 3°C per 1000 ft | **Absolutely unstable** | Parcel keeps rising, accelerating. Free convection. |
| Between DALR and SALR | **Conditionally unstable** | Stable for dry air, unstable once saturated. Most common in summer convection. |
| Less than SALR | **Absolutely stable** | Parcel sinks back. No convection. |
| Zero or negative (temperature constant or *increasing* with altitude) | **Inversion** | Strongly stable. Parcels trapped below. |

## Reading stability from a briefing

Most briefings give you the data you need:

### From the cross-section chart

The cross-section temperature values at each altitude let you compute the lapse rate directly. For each pair of altitudes, calculate the difference per 1000 ft.

**Example (from a real briefing):**
- FL10 (1000 ft): +13°C
- FL20 (2000 ft): +12°C
- FL30 (3000 ft): +12°C
- FL40 (4000 ft): +10°C
- FL60 (6000 ft): +6°C

Lapse rates between layers:
- 1000-2000 ft: 1°C/1000 ft (very stable)
- 2000-3000 ft: 0°C/1000 ft (inversion / isothermal)
- 3000-4000 ft: 2°C/1000 ft (still stable, near ISA)
- 4000-6000 ft: 2°C/1000 ft (stable, near ISA)

This profile shows a stable atmosphere overall, with a small isothermal layer between 2000-3000 ft. Mountain wave can form readily; convective thermals will not.

### From a skew-T or upper-air sounding

If the user provides a skew-T diagram or a sounding, the analysis is more direct. Look for:
- The **convective temperature** — the surface temperature required to break through the morning inversion and start convection.
- The **CAPE** (Convective Available Potential Energy) — joules per kg, indicates the strength of potential convection.
- The **lifted index** and **K-index** — convective indices.

For VFR purposes, simple rules of thumb:
- Surface lapse rate steeper than 3°C/1000 ft = thermals will develop
- CAPE > 1000 J/kg = strong convection possible
- CAPE > 2500 J/kg = severe convection likely

### From METARs

Compare current temperature to forecast high. If today's high is much warmer than the surrounding station temps, surface heating is active and thermals should be running.

## Identifying inversions

An inversion is a layer where temperature **increases** with altitude — opposite to normal. They cap the boundary layer and trap air, smoke, and pollutants below them.

Three common inversions:

### 1. Surface (radiation) inversion

Forms overnight as the ground radiates heat away. Cold air pools near the surface, warmer air sits above. Typical depth: 100-500 m. Always strongest just before sunrise.

**How to spot it:** A briefing for an early-morning flight will show surface temperatures *colder* than 1000 ft and 2000 ft temperatures. If the surface is +5°C and 2000 ft is +12°C, you're looking at a 7°C inversion.

**Pilot relevance:**
- Strong stability at low altitude
- Mountain wave more likely to develop overnight
- Very smooth conditions in cruise *above* the inversion
- Density altitude reads warmer than indicated when below inversion (denser air than expected)
- Visibility often poor — inversions trap haze, smoke, fog, smog

### 2. Subsidence inversion

Forms within high-pressure systems where air aloft is descending and warming adiabatically. The descending warm air pushes down on the cooler air below, creating an inversion at typically 3000-8000 ft.

**How to spot it:** Cross-section showing an isothermal or warming layer between 3000 and 8000 ft, especially during a high-pressure pattern. Common in summer over the West Coast (the marine inversion).

**Pilot relevance:**
- Caps thermal development — convection doesn't penetrate above the inversion
- Smooth flight above the inversion, often warmer than below
- Very smooth above, often bumpy thermals below in afternoon
- Sometimes smoky/hazy below, clear above

### 3. Frontal inversion

A frontal surface is itself an inversion (warm air over cold air at a warm front). At cruising altitude crossing a front, you may transit a layer 200-1000 ft thick of inverted lapse rate.

## Thermals at low altitude (what affects VFR)

Thermals are columns of rising warm air, formed when the surface is heated unevenly. The *uneven* part matters — uniform heating produces uniform mixing, not concentrated thermals.

### What produces strong thermals

- Sun-warmed dark surfaces (ploughed fields, paved areas, rocky south slopes)
- Adjacent cooler areas (forest, water, snow) that don't heat as fast — the contrast drives the circulation
- Clear sky and low humidity (more solar reaches the surface)
- Light wind aloft (thermals stay coherent rather than shearing apart)
- Time of day: thermals build through the morning, peak 13:00-16:00 local, die after sunset

### Thermal strength

Indicated by how quickly the surface heats relative to the air above it (lapse rate). Cold air mass over warm ground = strong thermals. Warm air mass over cool ground = weak or none.

Glider pilots use 200 fpm (1 m/s) as the threshold for "useful" thermals. From a power pilot's perspective:
- 200-500 fpm thermals = light bumps, pleasant flying
- 500-1000 fpm thermals = moderate turbulence, sustained corrections needed
- 1000+ fpm thermals = severe turbulence, possibly cumulonimbus development

### Visual cues for thermals

- **Cumulus humilis** ("fair weather cumulus") — the classic indicator. Bases at the convective condensation level, typically 3000-6000 ft AGL. Each cumulus = a thermal.
- **Dust devils** on dry ground = strong surface thermals
- **Soaring birds (raptors)** circling without flapping = riding a thermal
- **Smoke or dust columns** rising vertically = thermals
- **Glider activity** in the area — they go where thermals are

### Vertical extent of thermals

Thermals rise until they reach the inversion or until they cool to ambient temperature. The **convective boundary layer** is the depth of well-mixed thermal air, typically:
- 1000-2000 ft AGL on weak days
- 4000-6000 ft AGL on moderate convective days
- 8000-12000 ft AGL on strong convective days
- Up to 18,000-20,000 ft on severe-storm days

**Pilot rule of thumb:** Cruise *above* the cumulus base if you want smooth air. Below cumulus base = inside the convective layer = bumpy.

## Where thermals interact with terrain

This is where the day-VFR turbulence picture gets complicated. Thermals don't just exist in still air — they interact with the wind, the slope, and the ridges.

### Slope thermals

Sun-facing slopes (south-facing in northern hemisphere, north-facing in southern) heat earlier and faster than horizontal ground. Thermals tend to release from these slopes. If you're flying along a sun-facing slope, expect:
- Updrafts close to the slope
- Sink in the lee shadow side
- Convergence and possible cloud formation at the ridge top

### Ridge convergence

When thermals from both sides of a ridge converge at the top, they reinforce each other and produce a strong line of lift along the ridgeline — **and possibly a cloud street** parallel to the ridge.

### Thermal vs. mechanical turbulence

In moderate wind, both phenomena can be active. The combined turbulence is worse than either alone:
- Mechanical eddies break up thermal coherence, making the bumps smaller but more frequent
- Thermals embedded in mechanical turbulence punch through the rotor zone irregularly

### When thermals stop mattering

- **After sunset** — surface stops heating, thermals die, conditions smooth out
- **Above the convective boundary layer** — get above cumulus base for smooth cruise
- **Under overcast** — incoming solar reduced, thermals weaker
- **Over water** — water heats slowly and evenly, almost no thermals over open ocean
- **In very strong wind** — thermals shear apart, you get continuous mechanical turbulence instead

## Computing the convective day picture

Given a briefing, the skill should answer: "Will this be a thermal day, and if so, how strong?"

**Step 1 — Surface heating capacity:**
- Time of day (after 11:00 local, before 18:00, peak at 14:00-15:00)
- Sky cover (CLR or FEW = full sun, BKN = partial, OVC = minimal)
- Time of year (summer = strong, winter = weak)
- Latitude (low latitudes = strong, high = weak)

**Step 2 — Lapse rate:**
Compute from the cross-section temps. Steeper than 2°C/1000 ft below 6000 ft = potential for convection if the surface heats enough.

**Step 3 — Inversion height:**
Identify the lowest inversion. Thermals will be capped at that altitude. If the lowest inversion is at 4000 ft, the convective boundary layer can grow to 4000 ft AGL but no further.

**Step 4 — Wind aloft:**
< 15 kt = thermals stay coherent, classic puffy cumulus day. > 25 kt = thermals shear apart, you get continuous mechanical turbulence with no organized thermals.

**Step 5 — Synthesize:**
- Strong heating + steep lapse rate + low inversion + light wind = strong but capped thermals, classic afternoon convection day
- Strong heating + steep lapse rate + no inversion + light wind = deep convection day, possibly thunderstorms
- Strong heating + shallow lapse rate + light wind = weak thermals, smooth day
- Cold cloudy day or post-frontal cool air mass + nothing = no thermals

## What to recommend

For a VFR pilot facing a thermal day:

1. **Cruise altitude:** above the convective boundary layer. If cumulus bases are at 5000 ft, fly at 6500 or 7500. Above the bases is smooth (and the cumulus are visual cues for what's below).

2. **Time of day:** for smooth flying, fly before 10:00 local or after 18:00 local in summer. The morning before convection starts and the evening after it dies are the smoothest parts of the day.

3. **Altitude management around terrain:** a sun-warmed south-facing slope will give you 200-500 fpm of free climb. A north-facing slope or a shaded valley will sink at the same rate. Plan altitudes accordingly.

4. **Watch for cumulus growth:** if cumulus tops are growing taller than they are wide, conditions are becoming convectively unstable. Cumulonimbus development possible. Land or divert before the storm matures.

5. **Cruise altitude during outflow events** — outflow + thermals = double trouble. The synoptic outflow drives mechanical turbulence; thermal activity adds vertical excursion. Fly higher than you would for either alone.

## Putting it all together — example

Briefing for a flight at 14:00 local in summer, BC south coast:
- Surface temp at YVR: +24°C
- 1000 ft: +21°C (lapse rate -3°C/1000 ft, near DALR — unstable)
- 3000 ft: +14°C (lapse rate -3.5°C/1000 ft — unstable)
- 5000 ft: +9°C (lapse rate -2.5°C/1000 ft — conditionally unstable)
- 8000 ft: +1°C (lapse rate -2.7°C/1000 ft — slightly stable)
- Cumulus reported at 4500 ft, FEW to SCT
- Wind aloft: 270° at 12 kt at 6000 ft

Synthesis:
- Strong heating, lapse rate near DALR up to 5000 ft = strong thermals expected
- Convective boundary layer up to about 5000 ft (matches reported cumulus base)
- Wind at 12 kt is moderate — thermals coherent, organized
- Recommend cruise at 6500 or 7500 (above cumulus base, smooth)
- If staying low (3000 ft VFR sightseeing), expect 500 fpm thermals, moderate bumps, especially over sun-heated land
- Over water (Strait of Georgia) — thermals weaker, smoother
- After 19:00 local, thermals die, smooth

This kind of analysis is what the user should get when asking "what's the thermal picture today?"
