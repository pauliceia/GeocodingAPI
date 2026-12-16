## Places List


### GET /api/geocoding/placeslist

This method gets the registered addresses as simple text, in natural language: street name, number and year.

- Parameters: none.
- Examples:
    - Get the list of addresses: http://localhost:3000/api/geocoding/placeslist
    - Using curl: ```curl "http://localhost:3000/api/geocoding/placeslist"```
- Send (in Body): nothing.
- Send (in Header): nothing.
- Response: a JSON with an array of texts, one for each address, in the format `"<street name>, <number>, <year>"`. Example:
    ```javascript
    [
        "alameda barao de piracicaba, 34, 1908",
        "alameda barao de piracicaba, 59, 1908"
    ]
    ```
- Error codes:
    - 500 (Internal Server Error): the API could not connect to the database. The response is `{"success": false, "data": <error>}`.
- Notes:
    - Only the addresses of the table `places_pilot_area2` with a number greater than 1 are listed.
    - The list is ordered by street name, first year, last year and number.
    - The texts have the same format that is expected by [Geolocation](geolocation.md), so this list can be used, for example, to suggest addresses to the user.
