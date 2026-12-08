---
layout: page
title: EV Charging Priority Index
description: Interactive neighborhood-level geospatial policy index for Rotterdam built with CBS open data, Python, GeoPandas, and Folium.
img: assets/img/ev_priority_map_preview.svg
importance: 1
category: geospatial
---

An interactive neighborhood-level policy index identifying priority areas for public electric vehicle (EV) charging infrastructure in **Rotterdam**. Built using official open demographic and mobility data from **Statistics Netherlands (CBS)** and delivered as a lightweight, self-contained interactive web map.

<div style="margin: 1.5rem 0 0.75rem 0;">
  <iframe
    src="{{ '/assets/html/ev_priority_map.html' | relative_url }}"
    title="EV Charging Priority Index — Rotterdam Interactive Map"
    width="100%"
    height="620"
    style="border: 1px solid var(--global-divider-color); border-radius: 8px; box-shadow: 0 2px 10px rgba(0, 0, 0, 0.08); background-color: #f8f9fa;"
    loading="eager"
  ></iframe>
</div>

<div class="caption" style="display: flex; justify-content: space-between; align-items: center; flex-wrap: wrap; gap: 0.5rem; text-align: left;">
  <span>Hover over any neighborhood to inspect its priority score, population density, and vehicle ownership. Zoom and pan to explore.</span>
  <a href="{{ '/assets/html/ev_priority_map.html' | relative_url }}" target="_blank" rel="noopener noreferrer">
    <strong>Open full-screen map &nearr;</strong>
  </a>
</div>

---

### Policy Context

Municipalities expanding public EV charging networks face a classic spatial allocation problem: limited grid capacity and street space require prioritizing neighborhoods where latent charging demand is highest. Static tables obscure spatial clustering across districts, whereas an interactive choropleth makes trade-offs immediately legible to planners, policymakers, and infrastructure operators.

### Methodology & Data Pipeline

The index combines official neighborhood boundaries and socioeconomic indicators from the **CBS Wijk- en Buurtkaart** into a reproducible Python geospatial workflow:

1. **Spatial filtering:** Isolated the municipality of Rotterdam (`91` land neighborhoods) and excluded water polygons so rivers, canals, and port basins do not distort visual interpretation.
2. **Data cleaning:** Converted CBS suppressed/missing sentinel values (`-99997`) to explicit missing values, styled distinctly as _No data_ (`14` industrial, port, and non-residential neighborhoods; `77` neighborhoods scored).
3. **Outlier-resistant normalization:** Applied min–max normalization capped at the **95th percentile** to both indicators so extreme outliers do not compress the visual contrast across typical residential neighborhoods.
4. **Composite scoring & cartography:** Combined **population density** (residents per km²) and **passenger cars per household** with equal weights (50/50) on a `0–100` scale, classified into five quantiles (`YlOrRd`) on a CartoDB Positron basemap with hover highlights and interactive tooltips.

### Key Findings (Rotterdam)

Across the `77` scored neighborhoods, the composite index ranges from **5.6** (Nieuw Mathenesse) to **68.9** (Spangen).

| Neighborhood            | EV Priority Index (0–100) | Pop. Density (/km²) | Cars per Household |
| :---------------------- | ------------------------: | ------------------: | -----------------: |
| Spangen                 |                      68.9 |              16,675 |                0.6 |
| Witte Dorp              |                      66.9 |              13,562 |                0.7 |
| Bloemhof                |                      63.9 |              17,930 |                0.5 |
| Carnisse                |                      63.9 |              19,844 |                0.5 |
| Oude Noorden            |                      63.5 |              17,205 |                0.5 |
| Kop van Zuid - Entrepot |                      63.4 |              14,745 |                0.6 |
| Nesselande              |                      63.2 |               4,576 |                1.1 |

The index highlights **two distinct demand profiles** that require different charging rollout strategies:

- **High-density inner-city neighborhoods** (such as _Spangen_, _Bloemhof_, _Carnisse_, and _Oude Noorden_), where moderate car ownership per household is multiplied by very high residential density and limited private off-street parking.
- **Car-dependent outer neighborhoods** (such as _Nesselande_, at `1.1` cars per household), where lower density is offset by high household vehicle ownership.

### Tools & Deliverables

- **Geospatial stack:** Python, GeoPandas, NumPy, Folium / Leaflet, CBS Open Data (GeoPackage)
- **Deliverable:** Self-contained HTML web map requiring no backend server, ready for browser sharing, executive briefings, or embedding in client portals.
