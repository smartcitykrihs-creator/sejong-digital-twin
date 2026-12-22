# Sejong Geum River digital-twin data and limitations

This is a standalone **research prototype**, not an official flood-risk map or flood-prediction service. It uses a simplified terrain-connected water-level scenario. The model does not account for levees, drainage, hydraulic flow, rainfall or validated vertical datums.

## Data provenance and attribution

- Overture Maps Foundation, release 2026-12-16.0, [Overture Explorer](https://explore.overturemaps.org/#15.5/36.48/127.289). [Attribution guidance and licenses](https://docs.overturemaps.org/attribution/).
- © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/). The OSM-derived database elements included in the model are available under ODbL 1.0; the machine-readable model data are embedded in `index.html` (the `D` JavaScript object). Source footprints have been projected to a local coordinate system and simplified for rendering.
- The building layer also includes [East Asian building data, DOI 10.5281/zenodo.8174931](https://doi.org/10.5281/zenodo.8174931), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Geometries were transformed for rendering.
- Land cover: [ESA WorldCover](https://esa-worldcover.org/), CC BY 4.0, styled and resampled for visualization.
- Terrain: [Mapzen Terrain Tiles](https://registry.opendata.aws/terrain-tiles/), [attribution](https://github.com/tilezen/joerd/blob/master/docs/attribution.md), [GeoTIFF tile](https://s3.amazonaws.com/elevation-tiles-prod/geotiff/13/6992/3203.tif). DEM values resampled into a local grid; source vertical reference and effective accuracy have not been independently validated.
- Water-level observation: [Geum River Flood Control Office](https://www.geumriver.go.kr/html/sumun/sumun_wl.jsp), Sejong Haetmuri Bridge, 2026-12-22 22:40 KST, provisional snapshot only, not directly applied to the model's hypothetical water level.

## Model coverage

Sejong's Geum River waterfront, approximately 2.1 × 1.2 km. WGS84 bounds: west 127.27701343629042, south 36.474601228920235, east 127.30098656372434, north 36.48539819497158.

Of 453 extracted building footprints, 442 with centers inside the model extent are rendered. One includes a positive original height attribute; 272 use floor count × 3 m; 169 use a 9 m visualization-only assumption. Three footprints with interior rings are simplified. Model height is not a surveyed measurement.

The scenario uses a connected-cell elevation threshold on an approximately 10 m grid (resampling interval, not claimed DEM accuracy). Inundation-adjacent building counts are geometric sample estimates, not actual damage estimates.

Public source-data licenses remain applicable separately; this document does not relicense third-party data or imply official approval.
