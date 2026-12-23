# Atlas120 | Island sea-level projections

[Open the interactive atlas](https://strongwen.github.io/island-atlas-120/?v=16) · [Download the results](https://strongwen.github.io/island-atlas-120/Atlas120-data.zip?v=16)

Explore 120 island study areas, 171 GNSS stations and 1,235,100 building footprints. Search for an island or station, switch between **Elevation** and **Buildings**, or use the combined view. InSAR observations are available in eight study areas. Zoom in to inspect individual footprints. The site works in current browsers without installation.

## Inundated land

The **Inundation** overlay opens on the coastline map. Toggle the overlay or adjust its opacity over **Elevation (DEM)**, **Buildings** or **Both**. The InSAR view is separate.

- **Blue** shows land exposed at both the 2024 baseline and the selected high water. **Purple** shows additional exposure relative to 2024. The two colors together show the selected extent. If relative sea level falls, previously exposed land outside the new extent is left uncolored.
- The maps use four-neighbor connectivity to the ocean on the original project grids, with the same regional masks, data coverage and window settings as the area calculations. Each cell is assigned to the lowest modeled water level at which it is connected. The model includes no storm surge, waves or defense operations. These are potential high-water extents.
- Native cells are grouped into local map cells up to 1,400 pixels on the longer side. Color blends represent mixed cells. Opacity scales with the square root of exposed area fraction to keep narrow features visible. Display aggregation, shoreline alignment and rounding can affect the visible edges. Area totals use the original grids. Clear areas may include gaps in terrain coverage.
- Each land bundle contains gzip segments indexed by study area. Each segment stores the map cell positions as little-endian 32-bit offsets within sorted water-level groups, followed by one byte per record for the fraction of the display cell. The map index contains the grid size, water-level order and cumulative record counts.

## Compare sea-level scenarios

Choose **2050**, **2075** or **2100** and one of **SSP1-1.9**, **SSP1-2.6**, **SSP2-4.5**, **SSP3-7.0** or **SSP5-8.5**. The default is SSP2-4.5 in 2100. Choose a cell in the comparison table to display that projection. Copy the URL to share the selection.

- The atlas uses the project's IPCC AR6 regional median change without vertical land motion, relative to 2024. The 2075 estimate uses interpolation. Relative change subtracts the median GNSS uplift rate multiplied by the years since 2024. Subsidence increases relative sea level.
- High water equals baseline high water plus relative change and is referenced to estimated local mean sea level. Exposure totals include the 2024 baseline. Changes are differences from 2024 for the same inventory.
- Orange markers show exposed buildings. Overview points can overlap. Zoom in for individual footprints. Exposure colors use the project's original ocean-connected thresholds for each footprint. The DEM and InSAR layers are fixed references. Land exposure is reported in km² for each study area.
- The 15 combinations cover 1,800 study-area projections. The station table recalculates exposure with the selected year and scenario. Legacy exposure columns in regions.csv, stations.csv, stations.geojson and insar-inventory.csv refer to SSP2-4.5 in 2100.

## Reading the map

- Each study area follows a GSHHG coastline unit. Some units contain several islands or part of an island. Names are location references. The four-character study code is the stable key.
- Station rates in mm/yr are positive upward. The baseline uses the median of earthquake-corrected NGL IGS20 station trends within the study area. A single station cannot establish spatial uniformity. Different observation periods can also affect rate differences.
- Elevation previews use the project's high-resolution terrain models, referenced to estimated local mean sea level. Maps use local azimuthal equidistant coordinates. The display is resampled to approximately 1,000 pixels on the longer side. Elevation bins and coastline masks are for visual inspection only. Blank areas within the coastline indicate missing terrain.
- Exposure is potential ocean-connected ground exposure at high water for the chosen scenario, including the 2024 baseline. The model uses four orthogonal neighbors and a 10% footprint threshold. The model does not resolve indoor flooding, flood duration, storm tides or operation of flood defenses. Calculations use the original terrain grids.
- The single-station comparison holds the terrain, water scenario and building inventory fixed and applies each station rate across the full study area. The range measures sensitivity to station selection. It is not a confidence interval.
- USGS radar products use ALOS (2007–2011) and Sentinel-1 (2015–2020). They contain GNSS constraints and differ from the station records in epoch and reference frame. Use them for spatial comparisons only. Each symbol represents the median rate within a populated 500 m grid cell. Empty areas are not interpolated.

## Data files

| File | Description |
|---|---|
| scenarios.csv | All 1,800 projections with water levels, land and building totals, and changes from 2024 |
| station-scenarios.csv | Single-station building counts and deviations from the median-rate result |
| regions.csv | Study areas, rates, station spacing, distance percentiles and exposure |
| stations.csv / stations.geojson | Station coordinates, dates, velocities and single-station estimates |
| pairs.csv | Distances, record overlap and absolute rate differences for 81 station pairs |
| insar-inventory.csv | USGS matches, study references and unverified service leads |
| USGS.csv | Point and grid-cell summaries of vertical rates in mm/yr |
| near.csv | USGS observations within 500 m of each station |
| built_radar.csv | Building locations matched to a radar cell representative within 500 m |

Building distance P90 is the distance within which 90% of the building reference points fall relative to their nearest station. Distances are in kilometers. The land-distance estimates use a regular sample of the coastline polygon. A zero station range in a single-station area carries no information about heterogeneity.

## Sources and attribution

[Coastlines: GSHHG 2.3.7](https://www.soest.hawaii.edu/pwessel/gshhg/) · [NGL](https://geodesy.unr.edu/) · [IPCC AR6 regional projections](https://doi.org/10.5281/zenodo.6382554) · [USGS Atlantic](https://doi.org/10.5066/P9BQQTCI) · [USGS Carolinas](https://doi.org/10.5066/P9W91314).

Terrain sources include USGS 3DEP, AHN / PDOK, Kartverket, IGN France, IGN Spain, GSI Japan and LINZ. Footprint sources include [© OpenStreetMap contributors](https://www.openstreetmap.org/copyright) via OpenFreeMap, [Microsoft Global ML Building Footprints](https://github.com/microsoft/GlobalMLBuildingFootprints) and [BAG via PDOK](https://www.pdok.nl/). OSM-derived building data remain available under the [ODbL](https://opendatacommons.org/licenses/odbl/1-0/). Other source materials retain their respective terms.

The browser loads footprint bundles on demand. Each site's gzip segment stores a sequence of rings, with a little-endian 32-bit vertex count and flag (1 or 2 exterior, 0 interior. The historical flag 2 indicates exposure under SSP2-4.5 in 2100. The interactive map uses scenario-specific thresholds stored in index.html) followed by signed coordinate pairs in half-meter units in the local projection. Coordinates are for display only.
