# Data of the GeocodingAPI

Shapefiles of the pilot area, one folder per table. The `loader` service of `docker-compose.yml` imports them into the `pauliceia` database (see "Data" in the main [README](../../README.md)).

| Folder | Rows | Geometry | Columns used by the API |
| :---- | :---- | :---- | :---- |
| `streets_pilot_area/` | 872 | lines | `id`, `name`, `first_year`, `last_year` |
| `places_pilot_area2/` | 5856 | points | `id`, `id_street`, `number`, `first_year`, `last_year` |
| `places_pilot_area/` | 15 | points | `id`, `id_street`, `number`, `first_year`, `last_year` |

- Coordinates in WGS 84 (EPSG:4326), as declared in each `.prj`. Encoding UTF-8 (`.cpg`).
- `places.id_street` points to `streets.id`.
- Every record has a geometry, and no street is a line with a single point. Keep it that way when updating the data: other tools of the platform, such as the layer upload of vgiws, reject the whole file otherwise.
- Streets and points must come from the same version of the data: the points are adjusted to the streets of their version.
- The "name2" and "name3" columns are in `streets_pilot_area/` for testing purposes.
