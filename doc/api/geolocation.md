## Geolocation


### GET /api/geocoding/geolocation/:textpoint,:number,:year/json

This method converts an address written in natural language (street name, number and year) into a geographic point.

- Parameters (they are part of the URL path, separated by commas):
    - textpoint (required): the name of the street (e.g. `rua araujo`). It is not case sensitive, and some abbreviations are expanded (see the notes);
    - number (required): the number of the address, a positive integer (e.g. `1`);
    - year (required): the year of the address, an integer (e.g. `1920`).
- Examples:
    - Get the point of an address: http://localhost:3000/api/geocoding/geolocation/rua%20araujo,%201,%201920/json
    - Using curl: ```curl "http://localhost:3000/api/geocoding/geolocation/rua%20araujo,%201,%201920/json"```
- Send (in Body): nothing.
- Send (in Header): nothing.
- Response: a JSON with two elements. The first one is a header with the time of the request. The second one is an array with the result. Example of an address found:
    ```javascript
    [
        {
            "createdAt": "20:25:57 23/09/2024",
            "type": "GET"
        },
        [
            {
                "name": "",
                "geom": "POINT(-46.6450083489439 -23.5465642428292)",
                "confidence": 1,
                "status": 1
            }
        ]
    ]
    ```
    Fields of the result:

    | Field | Description |
    |---|---|
    | `name` | How the point was obtained (see the notes). For an exact match it is the name of the place, which is usually empty |
    | `geom` | The point, in WKT format: `POINT(<longitude> <latitude>)` |
    | `confidence` | How reliable the point is (see the notes) |
    | `status` | `1` when a point was found and `0` when it was not |
    | `alertMsg` | Only when `status` is `0`: the text that explains why the point was not found |

    Example of an address that was not found:
    ```javascript
    [
        {
            "createdAt": "14:00:30 22/09/2018",
            "type": "GET"
        },
        [
            {
                "name": "Point not found",
                "alertMsg": "Não encontramos pontos necessarios para a geolocalização nesse logradouro no ano buscado (rua da moca, 177, 1938)",
                "status": 0
            }
        ]
    ]
    ```
- Error codes:
    - 200 (OK) with `"status": 0` and `"name": "Point not found"`: the address could not be geolocated. The field `alertMsg` says why. **The API does not use the code 404 for this case.**
- Notes:
    - How the street name is read: the text is converted to lowercase and the abbreviations below are expanded. After that, it must be **exactly equal** to the name stored in the database (which is in lowercase). Spaces after the commas of the URL are accepted, but a space **before** a comma becomes part of the name: `rua araujo ,1,1920` is not found.

        | Written | Becomes |
        |---|---|
        | `r.` | `rua` |
        | `a.`, `av.`, `avn.` | `avenida` |
        | `cap.` | `capitao` |
        | `11` | `onze` |
        | `15` | `quinze` |

    - How the point is obtained. The API tries the options below, in this order:

        | Result | `name` | `confidence` | When |
        |---|---|---|---|
        | Exact match | the name of the place (usually empty) | `1` | There is an address with this number whose period of validity includes the year (`first_year <= year <= last_year`) |
        | Extrapolation | `Point Spatial Extrapolated` | `0` | The number is higher than the highest number registered for the year. The point returned is the position of the last registered address, so it is only an approximation |
        | Interpolation | `Point Geolocated` | calculated | There is no exact match, but there are two reference points valid for the year: **p1**, the closest lower number, and **p2**, the closest higher number. The point is placed along the line of the street, proportionally to the position of the number between p1 and p2 |
        | Not found | `Point not found` | not returned | None of the above is possible |

    - Parity: p1 and p2 must have the same parity as the searched number (even numbers are used with even numbers, and odd with odd), because each side of the street has its own numbering. If there is no reference point on that side, the address is not found.
    - The value of `confidence` for an interpolated point is calculated by the API, from the year and from the position of the reference points.
    - Messages of `alertMsg` (they are written in Portuguese):

        | Message | Meaning |
        |---|---|
        | `Não encontramos pontos nesse logradouro referentes ao ano buscado (...)` | No address was found for the street name that was sent. Check the spelling of the name |
        | `Não encontramos pontos necessarios para a geolocalização nesse logradouro no ano buscado (...)` | The street exists, but there is no pair of reference points (p1 and p2) for that number and year |

        The text between parentheses repeats the street, the number and the year that were searched.
    - The endpoint uses the data of [Places](places.md) and [Streets](streets.md): the addresses and the geometry of the street.
    - The functions that calculate the point are described in [Controllers](../controllers/README.md).
