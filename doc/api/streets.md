## Streets


### GET /api/geocoding/streets

This method gets all the streets registered in the database. Each street is an object with its name, its period of validity and the line that draws it.

- Parameters: none.
- Examples:
    - Get all the streets: http://localhost:3000/api/geocoding/streets
    - Using curl: ```curl "http://localhost:3000/api/geocoding/streets"```
- Send (in Body): nothing.
- Send (in Header): nothing.
- Response: a JSON with an array of objects, one for each street. Example:
    ```javascript
    [
        {
            "id": 146,
            "street_name": "rua doutor almeida de lima",
            "street_geom": "MULTILINESTRING((-46.6166040525103 -23.5429721951838,-46.6155725826144 -23.5443667424054,-46.6146490057218 -23.5455807664603,-46.6108867895023 -23.5506516814547,-46.6096410464028 -23.5523598904046,-46.6097361952445 -23.5545989544175))",
            "street_firstyear": 1930,
            "street_lastyear": 2026
        },
        {
            "id": 147,
            "street_name": "rua paulo affonso",
            "street_geom": "MULTILINESTRING((-46.615445146038 -23.5445372347025,-46.6136253300938 -23.5433595337307))",
            "street_firstyear": 1930,
            "street_lastyear": 2026
        }
    ]
    ```
    Fields of each object:

    | Field | Description |
    |---|---|
    | `id` | Identifier of the street (it is the `id_street` of the addresses in [Places](places.md)) |
    | `street_name` | Name of the street |
    | `street_geom` | The line of the street, in WKT format (`MULTILINESTRING`) |
    | `street_firstyear` | First year in which the street is valid |
    | `street_lastyear` | Last year in which the street is valid |
- Error codes:
    - 500 (Internal Server Error): the API could not connect to the database. The response is `{"success": false, "data": <error>}`.
- Notes:
    - This endpoint is used by [Geolocation](geolocation.md) when the searched number is not registered. In such cases, knowing the geometry of a street makes it possible to calculate the position of a number based on two registered addresses.
    - Difference between [Streets](streets.md) and [Places](places.md): Streets returns the **streets** (lines) and Places returns the **addresses** (points).
