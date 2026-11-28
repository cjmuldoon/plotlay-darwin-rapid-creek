# How far up Rapid Creek does a 1 in 100 year storm tide reach, with 2100 sea levels?

**3.0 km.** The land the Northern Territory Government maps for a 1 in 100 year storm tide in a **2100 climate** (mean sea
level 0.80 m above the nominal 1990 level, and stronger cyclones) runs unbroken 2,999 m up Rapid Creek in
Darwin's northern suburbs, measured along OpenStreetMap's line of the creek from its mouth (the simplified files here
give 2,983 m; both are 3.0 km). Beyond that, along the
stretch measured, the line does not come back into the zone. Past today's water, the zone round the creek takes in
**147 ha of land** (153.2 ha less 6.4 ha of water today, OpenStreetMap's water with its coast at mean
high water).

This is a 2100 scenario, not a map of today's risk. For the homes inside the zones across Darwin, see the
[storm surge showcase](https://www.getplotlay.com/showcase/darwin-storm-surge/).

Made with [Plotlay](https://www.getplotlay.com/showcase/darwin-rapid-creek/): fly up the creek yourself in the
[3D example](https://app.plotlay.io/?example=darwin-rapid-creek) (no account needed).

![Flying up Rapid Creek in Plotlay's 3D view, the 2100 zone in blue ahead narrowing to its end](visuals/zone_end.png)

## What is here

| File | What |
|---|---|
| `data/geometry/storm_tide_2100_1in100_rapid_creek.geojson` | The 1 in 100 year storm tide zone, 2100 climate, cut to 2.4 km round the creek |
| `data/geometry/storm_tide_2100_1in100_rapid_creek.topojson` | The same for Power BI's Shape Map |
| `data/geometry/storm_tide_2100_1in100_rapid_creek_wkt.csv` | The same as CSV with WKT, for Power BI's Azure Maps or any table tool |
| `data/osm/rapid_creek_from_mouth.geojson` | OpenStreetMap's line of the creek from the mouth, 3.3 km (ODbL) |
| `data/osm/today_water_rapid_creek.geojson` | Today's water round the creek from OpenStreetMap through Plotlay's tiles: water areas, and channel lines with the width used (ODbL) |
| `data/tables/ground_along_creek.csv` | Ground heights along the line, from Plotlay's terrain tiles |
| `data/tables/reach.json` | The reach and where the zone ends |
| `python/darwin_rapid_creek.ipynb` | A notebook that measures the reach and the land added again (outputs kept) |
| `visuals/` | Stills from the flight in Plotlay's 3D view |

## Read it carefully

- **2100, not now.** The 0.80 m and the stronger cyclones come from the High Resolution Storm Tide and Climate Change
  Impacts Study (Systems Engineering Australia, 2010), mapped by GHD in 2013 at 1:25,000. A storm tide today would reach
  less land.
- **Storm tide, not rain flooding.** Flooding from the creek itself after heavy rain is not in the mapping.
- **Along the line.** The reach is measured along OpenStreetMap's line of the creek; a line drawn elsewhere in the
  channel would give a slightly different figure.
- **Not advice about any property.** For one property, the NT Government's NR Maps and the council are the places to look.

## Sources and licences

- Darwin Region Storm Surge mapping: Northern Territory Government, CC BY 4.0 (data.nt.gov.au).
- Ground: © Commonwealth of Australia (Geoscience Australia) 5 m LiDAR DEM, CC BY 4.0, and other open terrain models,
  via © Mapterhorn.
- Creek line: © OpenStreetMap contributors, ODbL 1.0 (`data/osm/`, kept apart).
- Aerial photo in the stills: Esri World Imagery.

Our tables and shapes are CC BY 4.0 and the code is MIT. Independent work using open data, not endorsed by the NT
Government or Geoscience Australia.
