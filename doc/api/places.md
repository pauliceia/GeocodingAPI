## Places


### GET /api/geocoding/places

This method gets all the addresses (places) registered in the database. Each address is an object with its number, its period of validity and the point where it is.

- Parameters: none.
- Examples:
    - Get all the addresses: http://localhost:3000/api/geocoding/places
    - Using curl: ```curl "http://localhost:3000/api/geocoding/places"```
- Send (in Body): nothing.
- Send (in Header): nothing.
- Response: a JSON with an array of objects, one for each address. Example:
    ```javascript
    [
        {
            "places_id": 2281,
            "id_street": 205,
            "street_name": "rua prates",
            "place_name": "",
            "place_number": 36,
            "place_firstyear": 1910,
            "place_lastyear": 2000,
            "place_geom": "MULTIPOINT(-46.6353579646462 -23.527721554132)"
        }
    ]
    ```
    Fields of each object:

    | Field | Description |
    |---|---|
    | `places_id` | Identifier of the address |
    | `id_street` | Identifier of the street where the address is (the `id` of the same street in [Streets](streets.md)) |
    | `street_name` | Name of the street |
    | `place_name` | Name of the place. In the current version it is always an empty text |
    | `place_number` | Number of the address |
    | `place_firstyear` | First year in which the address is valid |
    | `place_lastyear` | Last year in which the address is valid. If it is not filled in the database, `2000` is returned |
    | `place_geom` | The point of the address, in WKT format |
- Error codes:
    - 500 (Internal Server Error): the API could not connect to the database. The response is `{"success": false, "data": <error>}`.
- Notes:
    - The addresses come from the table `places_pilot_area2` (all the rows) and from the table `places_pilot_area` (only the rows with `number` equal to 0).
    - This endpoint is used by [Geolocation](geolocation.md) to find the reference points of an address.
    - Difference between [Places](places.md) and [Streets](streets.md): Places returns the **addresses** (points) and Streets returns the **streets** (lines).
