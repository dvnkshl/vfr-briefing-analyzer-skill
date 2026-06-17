# Free aviation data sources and external links

This reference covers the data sources the skill can pull from to enrich the analysis, and how to build links to external visualization tools.

All sources here are **free**, **no API key required**, and **suitable for non-commercial use**. The skill should fetch from them when the briefing the user provided is incomplete or out of date, when the user asks for current conditions, or when verifying forecast vs. current.

## Primary sources

### NOAA / FAA Aviation Weather Center (US)

**Endpoint:** `https://aviationweather.gov/api/data/`

The official US aviation weather data, free, no API key. Coverage is global for METAR/TAF (any ICAO station that reports). PIREPs and SIGMETs are US-only.

**Common endpoints:**

```
# METARs
https://aviationweather.gov/api/data/metar?ids=CYVR&format=json

# Multiple stations
https://aviationweather.gov/api/data/metar?ids=CYVR,CYAZ,CZBB&format=json

# TAFs
https://aviationweather.gov/api/data/taf?ids=CYVR&format=json

# PIREPs (US only, but useful for actual reported turbulence)
https://aviationweather.gov/api/data/pirep?id=CYVR&distance=200&format=json

# Winds aloft (US grid)
https://aviationweather.gov/api/data/windtemp?region=us&level=low&fcst=06&format=json
```

Set a custom user-agent header to avoid being filtered:
```python
headers = {'User-Agent': 'VFR-Briefing-Analyzer/1.0 (contact@example.com)'}
```

### Open-Meteo

**Endpoint:** `https://api.open-meteo.com/v1/forecast`

Free, no API key, global coverage. Excellent for upper-level winds and pressure-level temperatures anywhere in the world. Critical for non-US routes where the FAA winds-aloft grid doesn't apply.

**For VFR low-altitude analysis:**

```
# Surface + low-altitude winds, temps, CAPE
https://api.open-meteo.com/v1/forecast
  ?latitude=49.20&longitude=-123.18
  &hourly=temperature_2m,temperature_1000hPa,temperature_925hPa,
          temperature_850hPa,temperature_700hPa,
          wind_speed_1000hPa,wind_direction_1000hPa,
          wind_speed_925hPa,wind_direction_925hPa,
          wind_speed_850hPa,wind_direction_850hPa,
          wind_speed_700hPa,wind_direction_700hPa,
          cape,convective_inhibition,
          freezing_level_height,boundary_layer_height
  &forecast_hours=24
```

**Pressure levels and approximate altitudes:**
- 1000 hPa ≈ surface to 100 m
- 925 hPa ≈ 800 m / 2,600 ft
- 850 hPa ≈ 1,500 m / 4,900 ft
- 700 hPa ≈ 3,000 m / 9,800 ft
- 500 hPa ≈ 5,500 m / 18,000 ft

**Variables that matter for the skill:**
- `temperature_*hPa` — for lapse rate calculation, inversion detection
- `wind_speed_*hPa`, `wind_direction_*hPa` — upper winds
- `cape` — convective potential (J/kg)
- `convective_inhibition` — energy needed to start convection (J/kg)
- `freezing_level_height` — meters AMSL
- `boundary_layer_height` — meters AGL, top of the mixed layer

### NAV CANADA AWWS (Canadian)

**Endpoint:** `https://plan.navcanada.ca/weather/api/`

Canadian aviation weather. The skill cannot easily fetch from this directly without a session, but the user's CFPS-generated briefing already has this data. If the user gives a route but no briefing, they should be directed to generate one at `https://plan.navcanada.ca`.

### Marine wind buoys (Environment Canada / NDBC)

For coastal flying, marine buoys are often more accurate than airport METARs because they're in the channel where the wind is doing what you actually care about.

**Environment Canada (Canadian waters):**
```
https://weather.gc.ca/marine/forecast_e.html
# Specific stations: WAS (Pam Rocks), 46036 (Sentry Shoal), 46146 (Halibut Bank)
```

**NDBC (US waters):**
```
https://www.ndbc.noaa.gov/data/realtime2/{station}.txt
# e.g., 46087 La Perouse Bank
```

These give 10-minute-or-better wind observations directly from the water.

## Computing things from this data

### Lapse rate from pressure-level temperatures

Get temps at multiple pressure levels (Open-Meteo). Convert pressure to approximate altitude with the standard atmosphere:

```python
# Standard atmosphere altitude for pressure (good approximation up to FL400)
def pressure_to_altitude_ft(pressure_hpa):
    return 145366.45 * (1 - (pressure_hpa / 1013.25) ** 0.190284)

# Lapse rate between two levels in °C / 1000 ft
def lapse_rate(temp1_c, alt1_ft, temp2_c, alt2_ft):
    return (temp2_c - temp1_c) / ((alt2_ft - alt1_ft) / 1000)
```

A negative lapse rate means temperature decreases with altitude (normal). A positive lapse rate is an inversion.

### Inversion detection

```python
def find_inversions(temps_celsius, altitudes_ft):
    """Returns list of (lower_alt, upper_alt, magnitude) for each inversion layer."""
    inversions = []
    for i in range(len(temps_celsius) - 1):
        if temps_celsius[i+1] > temps_celsius[i]:
            magnitude = temps_celsius[i+1] - temps_celsius[i]
            inversions.append((altitudes_ft[i], altitudes_ft[i+1], magnitude))
    return inversions
```

An inversion of >2°C in a layer is operationally significant — it caps thermals and supports mountain wave.

### Convective day classification

```python
def classify_convective_day(surface_temp_c, lapse_rate_to_3000ft, cape_jkg, wind_speed_at_ridge_kt):
    """Returns one of: 'no_thermals', 'weak', 'moderate', 'strong', 'severe'"""
    if cape_jkg is None or cape_jkg < 100:
        return 'no_thermals'
    if cape_jkg < 500 and lapse_rate_to_3000ft > -2.5:
        return 'weak'
    if cape_jkg < 1500:
        return 'moderate'
    if cape_jkg < 2500:
        return 'strong'
    return 'severe'
```

## External visualization links

The skill should provide links to external visualization tools so the pilot can explore the data interactively — especially for spatial understanding that's hard to convey in chat.

### Wind Vector (windvector.app) — primary recommendation

Wind Vector is a 3D wind visualization that shows pressure-level and surface-level wind cubes with terrain rendered underneath. Free, no signup, runs in browser.

**URL hash format:**
```
https://windvector.app/#lat={SW_LAT}&lng={SW_LNG}[&tab=surface][&turb=1][&icing=1][&storm=1]
```

**Key parameters:**
- `lat`, `lng` — **SW corner** of the tile in decimal degrees. Tile span is auto-determined by zoom level (5° default at zoom 1).
- `tab=surface` — show boundary-layer wind at 10m and 80m AGL (instead of pressure-level cubes). Use this for low-altitude VFR visualization.
- `turb=1` — turbulence overlay (highlights regions with strong vertical velocity)
- `icing=1` — icing overlay (highlights regions with icing risk)
- `storm=1` — storm signature overlay (multi-variable storm proxy)

**Building the URL for a route:**

Given route waypoints, compute the centroid (or use the midpoint of the longest leg), then offset by ~2.5° to get the SW corner of a 5°×5° tile:

```python
def build_windvector_url(route_waypoints, low_altitude=True, include_turb=True):
    """
    route_waypoints: list of (lat, lng) tuples
    low_altitude: True for VFR boundary-layer view, False for pressure levels
    include_turb: True to enable turbulence overlay
    """
    # Find centroid
    avg_lat = sum(w[0] for w in route_waypoints) / len(route_waypoints)
    avg_lng = sum(w[1] for w in route_waypoints) / len(route_waypoints)
    
    # Offset by 2.5° to get SW corner of a 5° tile centered on route
    sw_lat = avg_lat - 2.5
    sw_lng = avg_lng - 2.5
    
    params = [f"lat={sw_lat:.2f}", f"lng={sw_lng:.2f}"]
    if low_altitude:
        params.append("tab=surface")
    if include_turb:
        params.append("turb=1")
    
    return f"https://windvector.app/#{'&'.join(params)}"
```

**Example for the CZBB → CYAZ route (Sechelt to Tofino):**

Centroid roughly at 49.1°N, 124.5°W. SW corner: 46.6°N, 127.0°W. Output:
```
https://windvector.app/#lat=46.60&lng=-127.00&tab=surface&turb=1
```

This gives the pilot a 3D view of the route area with surface boundary-layer wind and turbulence highlighted. They can fly the camera around and see the wind structure relative to the terrain.

**When to include the windvector.app link:**

Always provide one in Layer 3 (operational) or as part of the long-form PDF. Default to `tab=surface&turb=1`. Add `icing=1` if freezing level is anywhere along the route. Add `storm=1` if convective day is forecast.

**What to tell the user about the link:**

The link is a visualization aid, not authoritative briefing data. Wind Vector pulls from public weather model data and is excellent for spatial intuition. The pilot should still use their official briefing source (CFPS, ForeFlight, FAA briefer) as the basis for filing and go/no-go decisions.

### SkewT-LogP for soundings (US)

For users who want to inspect the actual sounding profile:

```
https://www.spc.noaa.gov/exper/soundings/
# Then click the nearest sounding station to the route
```

Or programmatically via:
```
https://rucsoundings.noaa.gov/get_soundings.cgi?
```

### Wind/turbulence Skew-T plots

For Canada and worldwide, the University of Wyoming sounding archive:
```
http://weather.uwyo.edu/upperair/sounding.html
```

### Highway and harbor webcams (visual sanity check)

For BC coastal flying, the most useful real-time visual checks:
- DriveBC Sea-to-Sky Highway cams
- Vancouver Port Authority harbor cams
- Whistler/Pemberton mountain cams

These show whitecaps on water (= 12+ kt wind), lenticular clouds (= active mountain wave), and visibility, all of which are hard to derive from numerical forecasts. Mention them as a final pre-flight check item, especially for marginal days.

## When to fetch live data

The skill should fetch from these APIs when:
1. The user provides a route but no briefing (skill builds the briefing from scratch)
2. The user's briefing is more than a few hours old and they're about to fly
3. The skill needs CAPE, freezing level, or pressure-level data not present in the briefing
4. The user asks "what's the wind doing right now?" or "is this still valid?"
5. Building a long-form PDF and wanting to fill in details the user's briefing didn't include

The skill should NOT make many small requests — fetch once with comprehensive parameters, parse, then operate on the data locally.

## Citation and attribution

When the analysis depends on data fetched from these sources, cite them:
- "Per NOAA Aviation Weather Center METAR for CYVR at 22:00Z..."
- "Per Open-Meteo forecast at 49.2°N, -123.2°W, 925 hPa wind is 280° at 22 kt..."
- "Wind Vector visualization: [link] shows the wind structure for your route area."

The user's official briefing is still the authoritative source — these supplements add context, they don't replace the briefing.
