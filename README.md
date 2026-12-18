# Pauliceia: GeocodingAPI

Between 1870 and 1940, the streets of São Paulo underwent significant changes in their names, layouts, and numbering systems. This API aims to identify historical addresses by querying a historical database compiled from documentary  sources.

It receives an address as it was written at the time (street, number and year) and returns the point where it was located in that year. In the front end, it feeds the "Search for an address" box: the suggestions that appear while typing and the point marked after the search.

The API does not depend on vgiws or GeoServer. It only needs a PostgreSQL database with PostGIS that has the tables of streets and numbered points. This repository has everything it needs: the data, in [`files/db`](files/db/README.md), and a `docker-compose.yml` that creates the database, loads the data and starts the API with a single command.

## How to contribute

Thank you for your interest in contributing to Pauliceia 2.0. Before opening an issue or a pull request, read the guidelines in [CONTRIBUTING.md](https://github.com/pauliceia/issues/blob/master/CONTRIBUTING.md).

## Requirements

- Docker with Docker Compose v2 (docker compose version)

The database (PostgreSQL 9.6 with PostGIS 2.4), GDAL and Node 8.9.4 run in containers, so there is no need to install them. On Windows, use WSL 2 (Ubuntu), with the repository inside the Ubuntu file system.

## How to run

### With the full platform (recommended)

Follow the README of [pdc](https://github.com/pauliceia/pdc), which sets up the whole platform (database, GeoServer, vgiws, geoserver-rest and front end), loads the shapefiles of files/db into its pauliceia database and runs this repository in the container pauliceia_geocoding. The API answers at http://localhost:3002.

### Alone, without the rest of the platform

```sh
git clone https://github.com/pauliceia/GeocodingAPI.git
cd GeocodingAPI
docker compose up -d
docker compose logs -f loader api
```

The compose file starts the database, loads the shapefiles of `files/db` into the `pauliceia` database and starts the API at `http://localhost:3000`. The first start takes a few minutes. It is ready when the loader prints `... loaded` for the three tables and the API prints `Listening on port 3000` (leave the logs with Ctrl+C). Then test:

```sh
curl "http://localhost:3000/api/geocoding/streets"; echo
curl "http://localhost:3000/api/geocoding/geolocation/rua%20araujo,1,1920/json"; echo
```

The first call must return the list of streets. The second call must return a `POINT` with `confidence` 1. Another option is the page `geocoding_visualizer.html, which works independently of the Pauliceia front end and displays the geocoding results on a map, allowing them to be geographically located.

The code of the repository is mounted in the container, and the API restarts by itself when a file changes. 
Daily Usage:

```sh
docker compose up -d      # start
docker compose stop       # stop (keeps the data)
docker compose down -v    # remove everything, including the database
```

The database is published at `localhost:5432` (user and password `postgres`, database `pauliceia`), to be inspected with `psql`, QGIS or any other client.

To update the data, replace the shapefiles inside `files/db/<table>/`, keeping the names, and run `docker compose up -d loader`. The full platform ([pdc](https://github.com/pauliceia/pdc)) loads the same files into its own `pauliceia` database, so both stay in sync. 

## Documentation

To understand how the source code is organized, check out:

- [API documentation](doc/api/README.md): each endpoint, with parameters, examples, responses and error codes
- [Controllers](doc/controllers/README.md): how the position of an address is calculated
- [Database](doc/database.md): tables, columns and rules of the data used by the API, and how it is loaded

## Troubleshooting

**The request keeps loading and the log shows `- - ms - -`** The API is running with Node 14 or newer, and the connection to the database never completes. Switch to Node 12, delete `node_modules` and install again with `npm install`.

**The search finds the address, but no point appears on the map.** The points were loaded as `MULTIPOINT`. Load them again with `docker compose up -d loader`, which keeps them as `POINT`.

**`ECONNREFUSED ...:5432` in the log right after `docker compose up`.** The API started before the database was ready. It restarts by itself; if it then prints `Listening on port 3000`, everything is fine.

**`error: relation "streets_pilot_area" does not exist`.** . The data was not loaded. Check the log of the load and list the tables of the database:
  ```sh
  docker compose logs loader
  docker exec -e PGPASSWORD=postgres geocoding_postgis psql -h localhost -U postgres -d pauliceia -c "\dt"
  ```
  `streets_pilot_area`, `places_pilot_area2` and `places_pilot_area` must appear, besides `spatial_ref_sys`, created by PostGIS. If they are missing, load them again with `docker compose up -d loader`.

- The API is connected to another database. Check the variables that the API is using:
  ```sh
  docker compose exec api env | grep DATABASE
  ```
  `DATABASE_HOST` must be `db` and `DATABASE_NAME` must be `pauliceia`, as set in `docker-compose.yml`.


**The search returns "Não encontramos pontos..." (`status: 0`).** The API is working, but there is no point for that street, number and year. Choose an address from `/api/geocoding/placeslist` (in the front end, from the suggestions that appear while typing).

**`port is already allocated` for 5432 or 3000.** Another program uses the port, usually a PostgreSQL installed on the system. Stop it, or change the left side of the mapping in `docker-compose.yml` (for example `"5433:5432"`).

## Pauliceia 2.0

Pauliceia 2.0 is an open source, collaborative web platform to map the history of São Paulo between 1870 and 1940. It is developed by the [Hímaco group](https://himaco.unifesp.br) (História, Mapas e Computadores, UNIFESP), and this service was originally created by researchers of INPE (Instituto Nacional de Pesquisas Espaciais).

## License

This work is licensed under a [Creative Commons Attribution 3.0 Unported License](https://creativecommons.org/licenses/by/3.0/).
