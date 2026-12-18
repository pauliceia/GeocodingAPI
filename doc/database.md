[← Back to the README](../README.md)

## Database

The API reads three tables from the `pauliceia` database (the name is set in `DATABASE_NAME`). The shapefiles in [`files/db`](../files/db/README.md) are the official version of these tables: `docker compose up -d` loads them (see [How to run](../README.md#how-to-run)).

The full platform ([pdc](https://github.com/pauliceia/pdc)) uses two databases, created from different repositories:

| Database | Created from | Used by |
|---|---|---|
| `pauliceia` | the shapefiles of this repository (`files/db`) | this API, and the reference layers of GeoServer |
| `pauliceia_test` | the SQL schema and test data of [vgiws](https://github.com/pauliceia/vgiws) | vgiws (users, layers, changesets) |

The folder `files/production` of vgiws has an old version of these shapefiles and is no longer used.

| Table | Rows | Geometry | Content |
|---|---|---|---|
| `streets_pilot_area` | 872 | `MULTILINESTRING` | One row per street, with the geometry of the street (a line) |
| `places_pilot_area2` | 5856 | `POINT` | The registered addresses (points), each one linked to a street |
| `places_pilot_area` | 15 | `POINT` | Complementary points. Only the rows with `number = 0` are returned by [Places](api/places.md), but the table must exist: the query of `/places` makes a `union` with it |

Columns used by the API:

| Column | Tables | Description |
|---|---|---|
| `id` | `streets_pilot_area` | Identifier of the street. The addresses are linked to the street by this column, so it must be the real identifier of the street (equal to its `id_street`) |
| `name` | `streets_pilot_area` | Name of the street. It must be stored in lowercase, because the searched street name is converted to lowercase and compared exactly, accents included |
| `id_street` | `places_pilot_area`, `places_pilot_area2` | Identifier (`id`) of the street where the address is |
| `number` | `places_pilot_area`, `places_pilot_area2` | Number of the address |
| `first_year`, `last_year` | all | Period in which the row is valid. An empty `last_year` means that the row is still valid (the API treats it as the year 2000) |
| `geom` | all | Geometry: a line (`MULTILINESTRING`) for streets and a point (`POINT`, never `MULTIPOINT`) for addresses |

The API joins the addresses to the streets with `id_street = id`, and it casts both columns to integer, so they can be stored as numeric.

Where each table is used: [Places](api/places.md), [Places List](api/placeslist.md) and [Streets](api/streets.md).


## Rules of the data

- **One identifier per street.** The `id` of a street is never repeated, and it is the one used by the addresses in `id_street`.
- **Addresses on their street.** Each address must be on (or very near) the line of its street. The addresses are adjusted to the streets of one version of the data, so streets and addresses must come from the same version: mixing versions puts the results on other streets.
- **Periods.** When a number changes in a year, the last year of the old numbering is the first year of the new one. A period with `first_year` greater than `last_year` is never valid.
- **Valid geometries.** Every record has a geometry, and no street is a line with a single point. The load skips records without geometry, but other tools of the platform, such as the layer upload of vgiws, reject the whole file.
- **Coordinates.** Each shapefile has its `.prj`, so that the load can convert the coordinates to WGS 84 (EPSG:4326).


## Loading the data

The `loader` service of `docker-compose.yml` runs `ogr2ogr`, from GDAL, once per table:

```sh
ogr2ogr -f PostgreSQL -overwrite \
  PG:"host=db port=5432 user=postgres password=postgres dbname=pauliceia" \
  /data/<table>/<table>.shp \
  -dialect sqlite -sql "SELECT * FROM <table> WHERE geometry IS NOT NULL" \
  -nln <table> -lco GEOMETRY_NAME=geom -t_srs EPSG:4326 -nlt <type>
```

| Option | Effect |
|---|---|
| `-overwrite` | drops and recreates the table, so the load can be run again |
| `-sql "... WHERE geometry IS NOT NULL"` | skips records without geometry, which would reach the front end as an empty `geom` |
| `-nln` | name of the table in the database |
| `-lco GEOMETRY_NAME=geom` | name of the geometry column, which the API expects to be `geom` |
| `-t_srs EPSG:4326` | converts the coordinates to latitude and longitude (WGS 84), using the `.prj` of the shapefile |
| `-nlt PROMOTE_TO_MULTI` | streets only: writes every line as `MULTILINESTRING`, since the shapefile mixes simple and multiple lines |
| `-nlt POINT` | addresses only: keeps them as `POINT`. The front end reads the result as `POINT(x y)` and cannot draw a `MULTIPOINT` |

No `-lco FID` option is used: the primary key gets the default name (`ogc_fid`), and the field `id` of the shapefile stays as a regular column with its original value. Do not use `-lco FID=id`: if the field `id` of the shapefile is decimal (it happens with files exported from QGIS), `ogr2ogr` prints `ERROR 1: Wrong field type for id` but ends with exit code 0, and the `id` of the table is replaced by 1, 2, 3... The addresses are then linked to the street that is in that position of the file.

To update the data, replace the files inside `files/db/<table>/`, keeping the names (`<table>.shp`, `.shx`, `.dbf`, `.prj`, `.cpg`), and run `docker compose up -d loader`. The shapefiles of the full data are in the repository [`database`](https://github.com/pauliceia/database) (`streets_pilot_area` and `places_pilot_area`). The table `places_pilot_area2` is generated by [`big_table_processing`](https://github.com/pauliceia/big_table_processing) from the spreadsheet of the researchers. Load streets and addresses from the same version of the data.

To see what was loaded:

```sh
docker exec -e PGPASSWORD=postgres geocoding_postgis psql -h localhost -U postgres -d pauliceia -c "\dt"
```


## Checks

Run them in the database after loading the data (for example with `docker exec -it -e PGPASSWORD=postgres geocoding_postgis psql -h localhost -U postgres -d pauliceia`). Each one must return no rows (or `0`), except the last one.

Streets whose `id` is different from `id_street`:

```sql
select id, id_street, name from streets_pilot_area where id::integer <> id_street::integer;
```

Addresses more than 50 m away from their street:

```sql
select s.id, s.name, count(*) as far_points, round(max(ST_Distance(a.geom::geography, s.geom::geography))::numeric) as max_distance_m
from places_pilot_area2 a join streets_pilot_area s on s.id::integer = a.id_street::integer
where ST_Distance(a.geom::geography, s.geom::geography) > 50
group by s.id, s.name order by max_distance_m desc limit 20;
```

Addresses whose street does not exist:

```sql
select count(*) as points_without_street from places_pilot_area2 a left join streets_pilot_area s on s.id::integer = a.id_street::integer where s.id is null;
```

Names used by more than one street that has addresses. This one may return a few names, usually squares ("praças" and "largos"):

```sql
select s.name, count(*) as streets, string_agg(s.id::text, ', ' order by s.id) as ids
from streets_pilot_area s
where s.name in (select name from streets_pilot_area where name is not null group by name having count(*) > 1)
  and exists (select 1 from places_pilot_area2 a where a.id_street::integer = s.id::integer)
group by s.name having count(*) > 1;
```
