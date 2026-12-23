# Atlas120 | Island elevation and vertical land motion

[Open the interactive atlas](https://strongwen.github.io/island-atlas-120/) · [Download the results](https://strongwen.github.io/island-atlas-120/Atlas120-data.zip)

Explore 120 island study areas, 171 GNSS stations and 1,235,100 building footprints. Search for an island or station, switch between **Elevation** and **Buildings**, or use the combined view. InSAR observations are available in eight study areas. Zoom in to inspect individual footprints. The site works in current browsers without installation.

## Reading the map

- Each study area follows a GSHHG coastline unit. Some units contain several islands or part of an island. Names are location references. The four-character study code is the stable key.
- Station rates in mm/yr are positive upward. The baseline uses the median of earthquake-corrected NGL IGS20 station trends within the study area. A single station cannot establish spatial uniformity. Different observation periods can also affect rate differences.
- Elevation previews use the project's high-resolution terrain models, referenced to estimated local mean sea level. Maps use local azimuthal equidistant coordinates. The display is resampled to approximately 1,000 pixels on the longer side. Elevation bins and coastline masks are for visual inspection only. Blank areas within the coastline indicate missing terrain.
- Exposure is potential ocean-connected ground exposure at high water under SSP2-4.5 in 2100, including the 2024 baseline. The model uses four orthogonal neighbors and a 10% footprint threshold. The model does not resolve indoor flooding, flood duration, storm tides or operation of flood defenses. Calculations use the original terrain grids.
- The single-station comparison holds the terrain, water scenario and building inventory fixed and applies each station rate across the full study area. The range measures sensitivity to station selection. It is not a confidence interval.
- USGS radar products use ALOS (2007–2011) and Sentinel-1 (2015–2020). They contain GNSS constraints and differ from the station records in epoch and reference frame. Use them for spatial comparisons only. Each symbol represents the median rate within a populated 500 m grid cell. Empty areas are not interpolated.

## Data files

| File | Description |
|---|---|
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

The browser loads footprint bundles on demand. Each site's gzip segment stores a sequence of rings, with a little-endian 32-bit vertex count and flag (1 normal, 2 exposed, 0 interior) followed by signed coordinate pairs in half-meter units in the local projection. Coordinates are for display only.
