# Briefing format reference

How to read the data products that show up in pilot briefings. Use this when the user pastes raw briefing data and you need to decode unfamiliar fields.

## NAV CANADA CFPS PDF briefing

The standard Canadian flight planning briefing. Generated at `plan.navcanada.ca`. Typical sections:

1. **Vertical cross-section chart** — the most useful single page. Plots wind barbs, temperature, terrain, and (sometimes) turbulence and icing along the flight path at multiple altitudes (FL010 through FL080+). Read this first.

2. **Wind/temp panels** — horizontal slices at FL060, FL120, FL180. Wind barbs on a regional grid.

3. **GFA panels** — Graphic Area Forecasts. Cloud and weather, icing/turbulence, freezing levels. Issued for 12 and 24 hour outlooks.

4. **METARs and TAFs** — for departure, destination, and en-route alternates.

5. **SIGMETs and AIRMETs** — hazardous weather advisories.

6. **NOTAMs** — pages and pages, filtered by route and altitude band.

## Wind barbs

The notation on cross-sections, FD plots, and weather charts. Each barb shows wind direction (the line points *into* the wind, opposite to flow) and speed:

- Bare line, no flags: calm to 5 kt
- Half barb (short tick): 5 kt
- Full barb (long tick): 10 kt
- Pennant (filled triangle): 50 kt

Add the barbs. A line with two full barbs and one half barb = 25 kt. A line with a pennant and a full barb = 60 kt.

Direction: the line points from the center to the direction the wind is *coming from*. A wind from 270° (westerly) is drawn as a line extending from the plotting point toward the west.

## FD (upper winds and temperatures aloft)

Alphanumeric forecast issued at 0000Z, 0600Z, 1200Z, 1800Z. Format:

```
FD CANADA   05012100Z 050000-051200
3000   YVR  YPS  ...
       2523  3015 ...
6000   2631-02 3009-05 ...
9000   2536-09 2811-08 ...
```

Decode the wind/temp groups:

- **First two digits** = direction in tens of degrees from true north. `25` = 250°, `09` = 090°.
- **Next two digits** = speed in knots. `23` = 23 kt.
- **+/- two digits after** = temperature in Celsius. `-02` = minus 2°C. At 3000 ft, temperature is omitted.

So `2523` at 3000 ft = wind 250° at 23 kt, temp not given.
`2631-02` at 6000 ft = wind 260° at 31 kt, temp -2°C.

**Special cases:**
- Direction 100-199 with speed 100-199 means add 50 to direction and subtract 100 from speed. `7307` = direction 230°, speed 107 kt. (This came up at FL390+ jet stream levels; rare for VFR.)
- Light and variable: `9900` = direction variable, speed less than 5 kt.

## METAR

Routine surface observation. Standard format (Canada):

```
METAR CYAZ 302200Z 30008G16KT 260V330 15SM SCT250 18/09 A3011 RMK CC3 SLP200
```

Decode:
- **CYAZ** — station identifier
- **302200Z** — date/time. 30 = 30th of the month, 2200Z = 22:00 UTC
- **30008G16KT** — wind 300° at 8 kt gusting 16 kt
- **260V330** — wind direction varying between 260° and 330°
- **15SM** — visibility 15 statute miles
- **SCT250** — scattered cloud at 25,000 ft AGL
- **18/09** — temperature 18°C, dewpoint 9°C
- **A3011** — altimeter 30.11 inches
- **RMK** — remarks
- **CC3** — Cirrocumulus 3/8 sky cover
- **SLP200** — sea level pressure 1020.0 mb

**Wind groups to flag:**
- Gusts >10 kt above sustained = mechanically disturbed, possibly lee-side
- Wide variable direction (>60° spread) = disturbed or convective
- High sustained wind = active synoptic event

## TAF

Aerodrome forecast. Format similar to METAR, with validity period and change groups:

```
TAF CYVR 302044Z 3021/0124 28009KT P6SM BKN220
     BECMG 0102/0104 VRB03KT
     FM011500 VRB03KT P6SM BKN200
     BECMG 0115/0117 28009KT
```

Decode:
- **3021/0124** — valid 30th 21:00Z to 1st 24:00Z
- **28009KT** — wind 280° at 9 kt
- **P6SM** — visibility greater than 6 statute miles
- **BKN220** — broken cloud at 22,000 ft
- **BECMG 0102/0104** — becoming, between 1st 02:00Z and 1st 04:00Z
- **VRB03KT** — variable direction at 3 kt
- **FM011500** — from 1st 15:00Z

## GFA (Graphic Area Forecast)

A multi-panel chart showing forecast weather over a region. Panels include:

- Clouds and weather (precipitation, ceiling, visibility) for the surface to FL150
- Icing, turbulence, and freezing level

Read the boxed annotations for specific hazards. Mountain wave SIGMETs and turbulence forecasts often appear here. Symbols:
- Hatching = IFR (low ceiling/visibility)
- Dotted = MVFR
- Open = VFR
- Triangle symbols = turbulence (light/moderate/severe)
- "T-storm" symbol = thunderstorm activity
- Numbers like "12" = freezing level in thousands of feet

## SIGMET / AIRMET

Hazardous weather advisories.

- **SIGMET** — significant hazard (severe turbulence, severe icing, volcanic ash, embedded thunderstorms, mountain wave). Take seriously.
- **AIRMET** — moderate hazards (moderate turbulence, IFR conditions, mountain obscuration). Lower threshold but still relevant.

The text format identifies the hazard, area, altitude range, and duration. A typical mountain wave SIGMET:

```
SIGMET ALFA 1 VALID 010600/011000 CZVR FIR
SEV MTW FCST CYVR-CYXX-CYYJ BLW FL180
```

= severe mountain wave forecast in the Vancouver FIR, below FL180, valid from 06:00Z to 10:00Z on the 1st.

## NOTAMs

Notices to airmen. Filtered in CFPS by route and altitude. Read all that apply to:
- Departure aerodrome (runway closures, fuel availability, navaid outages, displaced thresholds)
- Destination (same)
- En-route airspace (restricted areas, TFRs, blasting NOTAMs at low altitude)
- Significant FIR-wide notices

Format (ICAO):
```
F1747/26 NOTAMN
Q) CZVR/QRRCA/IV/BO/W/000/025/4920N12403W008
A) CZVR B) 2604291430 C) 2605011830
D) APR 29 30 1430-0230, MAY 01 1430-1830
E) RESTRICTED AREA CYR107 STRAIT OF GEORGIA ACT.
F) SFC G) 2500FT AMSL
```

- **A)** = applies to (FIR or aerodrome)
- **B)** = effective from
- **C)** = effective until
- **D)** = active periods (if not continuous)
- **E)** = the actual notice
- **F)/G)** = lower/upper altitude limit

## ForeFlight cross-section

The cross-section chart in ForeFlight (also Garmin Pilot has a similar product) plots:

- **X-axis:** waypoints along the route, at planned ETAs
- **Y-axis:** altitude in flight levels (FL010 = 1000 ft, FL060 = 6000 ft, etc.)
- **Wind barbs** at each waypoint and altitude
- **Temperature** in °C at each waypoint and altitude
- **Terrain** as a green silhouette below the flight path
- **Flight path** as a blue line
- **Tropopause** as a red dashed line near the top
- **Turbulence EDR** if available — color-coded shading on the chart, scale 0.0 to 1.0 (light to severe)

This chart is the single most useful page for terrain-induced turbulence analysis. Read it like this:

1. Identify the planned altitude on the y-axis (e.g., FL025 for 2,500 ft)
2. Trace it across the route — what's the wind at that altitude at each waypoint?
3. Compare to the wind at FL040, FL060 — does it match (smooth column) or shear (turbulence likely)?
4. Identify the highest terrain along the route
5. Apply the four ingredients for mountain wave

## SkyVector / FAA briefings (US)

Similar in content to the Canadian products but different layout. Key US-specific items:

- **TFRs** — temporary flight restrictions, sometimes large and sometimes short-notice. Always check.
- **Special-use airspace** — MOAs, restricted areas, prohibited areas. Times and altitudes vary.
- **Sectional and TAC charts** — equivalent of VNC and VTA.
- **Center weather advisories (CWA)** — short-term forecasts for hazards within an ARTCC area.

## Marine wind buoys (often most useful for coastal flying)

These aren't aviation products but are often the best real-time wind data for coastal flying:

**British Columbia:**
- Halibut Bank — mid-Strait of Georgia
- Sentry Shoal — north Strait of Georgia
- Pam Rocks — Howe Sound
- La Perouse Bank — west of Vancouver Island
- Environment Canada marine forecasts: weather.gc.ca/marine

**US west coast:**
- NDBC stations on coastal buoys: ndbc.noaa.gov

**Use:** Compare against the FD forecast. If the buoy is showing 25 kt and the FD forecast was 15 kt, the synoptic flow is stronger than predicted. Adjust the analysis.

## Webcams as a sanity check

Highway and coastal webcams give you a real-time visual of conditions:
- **BC Highways DriveBC cams** — Sea-to-Sky highway, Coquihalla, etc.
- **Whitecaps on the water** = real wind. The threshold for whitecaps is approximately 12 kt.
- **Lenticular cloud visible from a coastal webcam** = active mountain wave.
