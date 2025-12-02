# Tile-map-cartogram

Tile map cartograms, using both square and hexagon tiles.  
The aim is to provide a simple, reproducible workflow for creating schematic maps that are
easy to use in analysis and communication.

![Example hex tile map](figs/test_tiled_map.png)

## Features

- One tile (square or hexagon) per administrative area
- Tiles arranged to roughly match geographic locations and adjacencies
- Layouts stored as simple CSVs for re-use in other projects
- Python code for reading boundaries, building layouts and plotting maps
- Example notebooks showing each step

## Data

This repository does **not** include any administrative boundaries. You will need to download them yourself, for example the GeoJSON from:

- [Urban Redevelopment Authority (URA) – Master Plan Planning Area layer](https://data.gov.sg/collections/2104/view)

Place the files in:

```text
    data/raw/
            MasterPlan2019PlanningAreaBoundaryNoSea.geojson
```
