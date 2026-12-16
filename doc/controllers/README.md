[← Back to the README](../../README.md)

# Controllers Documentation

## What the controllers are

The controllers are small functions, in the folder `controllers/`, that do the "map math" of the geocoding. They do not read the database and they do not answer the user. The route `/geolocation` (in `routes/index.js`) calls them one after the other and uses their results ([Geolocation](../api/geolocation.md)).

Why they are needed: the database knows only some numbers of each street. For example, `rua araujo` has the numbers 2 and 10, but nobody registered the number 6. When someone asks for the number 6, the API estimates where it was: between the numbers 2 and 10, following the shape of the street. The controllers do this estimate.

| Step | Controller | In one sentence | Used by the API |
|---|---|---|---|
| 1 | [dictionary](dictionary.md) | writes the abbreviations of a street name in full (`r.` becomes `rua`) | yes |
| 3 | [lineLocate](lineLocate.md) | tells where a point is along a street, as a number from 0 (the start of the street) to 1 (the end).| yes |
| 4 | [lineSubstring](lineSubstring.md) | gets the corners of the street that are between two positions | yes |
| 6 | [searchPoint](searchPoint.md) | places the searched number between two known numbers (interpolation) | yes |
| 7 | [confidenceRate](confidenceRate.md) | calculates how reliable an estimated point is | yes |
| – | [lineMerge](lineMerge.md) | converts a `MULTILINESTRING` into a `LINESTRING` | yes |

The steps 2 and 5 are done by the route itself, not by a controller.


## How a point is calculated

If the searched number is registered for the year, the API only needs step 1 (to find the street by its name) and returns the registered point, with confidence `1`. If the requested number is not registered but falls between two registered points, the interpolation process follows these steps:

1. `dictionary` writes the abbreviations of the searched street name in full.
2. The route chooses the two known numbers closest to the searched one, with the same parity (even with even, odd with odd): **p1**, the closest lower number, and **p2**, the closest higher number.
3. `lineLocate` finds the position of p1 and of p2 along the street, as a fraction of its length.
4. `lineSubstring` gets the intermediate corners (vertices) between p1 and p2 when the street geometry is composed of multiple straight-line segments. This occurs when a street is digitized in QGIS using several connected line segments to represent curves or changes in its alignment.
5. The route joins p1, those vertices and p2 in one line, in this order.
6. `searchPoint` places the searched number on that line, proportionally to its position between the numbers of p1 and p2.
7. `confidenceRate` calculates the confidence of the point.

### Example: `rua araujo`, number 6, year 1920

The test data of [`files/db`](../../files/db/README.md) has, for 1920, the even numbers 2 and 10 in `rua araujo`. So the searched number 6 is estimated between them. These are the real values of each step:

| Step | What happens | Value |
|---|---|---|
| 1 | `dictionary('rua araujo')` | `rua araujo` (nothing to expand) |
| 2 | p1 is the number 2 and p2 is the number 10 | `POINT(-46.6450279 -23.5466352)` and `POINT(-46.6447343 -23.5456062)` |
| 3 | `lineLocate` of p1 and of p2 | `0.1993` and `0.4353` of the street |
| 4 | `lineSubstring(street, 0.1993, 0.4353)` | one vertex between them: `-46.64490 -23.54618` |
| 5 | line p1 → vertex → p2 | 3 points |
| 6 | `getPoint(line, 2, 10, 6)`: 6 is halfway between 2 and 10, so the point is halfway along the line | `POINT(-46.6448846 -23.5461197)` |
| 7 | `confidenceRateCode` | `0.7501...` |

```
street:    start ───────── p1 ────── vertex ────── p2 ───────────── end
position:  0              0.1993                  0.4353            1
number:                      2                      10
searched:                    └──── 6 is halfway: the point is at half of the path p1 → vertex → p2
```

This is what the API answers for `/geolocation/rua%20araujo,6,1920/json`: `"name": "Point Geolocated"`, the point above and `"confidence": 0.7501134980314197`. The API returns more decimal digits than the table.

## Geometry format

The controllers read the geometries as text in WKT format, and expect:

- a street (line) as `MULTILINESTRING((x y,x y,...))`, with double parentheses;
- a point as `POINT(x y)`.

In all of them, `x` is the longitude and `y` is the latitude. A vertex is a corner of the line of a street.
