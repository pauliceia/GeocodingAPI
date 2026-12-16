[← Back to the README](../../README.md)

# Controllers Documentation

## What the controllers are

The controllers are small functions, in the folder `controllers/`, that do the "map math" of the geocoding. They do not read the database and they do not answer the user. The route `/geolocation` (in `routes/index.js`) calls them one after the other and uses their results ([Geolocation](../api/geolocation.md)).

Why they are needed: the database knows only some numbers of each street. For example, `rua araujo` has the numbers 2 and 10, but nobody registered the number 6. When someone asks for the number 6, the API controllers estimates where it was: between the two known numbers that surround it, called **p1** (the lower one, here the number 2) and **p2** (the higher one, here the number 10). The stretch of the street between them is called the **stretch**. 

| Step | Controller | In one sentence | Used by the API |
|---|---|---|---|
| 1 | [dictionary](dictionary.md) | writes the abbreviations of a street name in full (`r.` becomes `rua`) | yes |
| 3 | [lineLocate](lineLocate.md) | tells where a point is along a street, as a number from 0 (the start of the street) to 1 (the end).| yes |
| 4 | [lineSubstring](lineSubstring.md) | gets the corners of the street that are between two positions | yes |
| 6 | [searchPoint](searchPoint.md) | places the searched number between two known numbers (interpolation) | yes |
| 7 | [confidenceRate](confidenceRate.md) | calculates how reliable an estimated point is | yes |
| – | [lineMerge](lineMerge.md) | converts a `MULTILINESTRING` into a `LINESTRING` | yes |

The steps 2 and 5 are done by the route itself, not by a controller.


## Two ideas used by the controllers

### A street is a chain of corners

The drawing of a street is a list of points, called **vertices** (here, *corners*), joined by straight pieces. See teh following example of a street segment with four corners, `A`, `B`, `C` and `D`:

```
            C─────────D
            │
            │
  A─────────B
```

In the format used by the controllers (WKT), it is written `MULTILINESTRING((0 0,10 0,10 10,20 10))`. Each pair is `x y` (longitude and latitude, in a real street):

| Corner | Coordinates |
|---|---|
| A | `0 0` |
| B | `10 0` |
| C | `10 10` |
| D | `20 10` |

### The position along a street

The **position** is a number from `0` to `1` that tells how far along the street a point is. It is measured by *walking along the drawing*, following its bends, and not in a straight line: `0` is the first corner, `1` is the last one, and `0.5` is the place where half of the walk is done.

In the example street each piece measures 10, so the whole street measures 30, and the corners are at these positions:

```
A───────────B───────────C───────────D
0           0.3333      0.6667      1
```

| Corner | Position | Why |
|---|---|---|
| A | `0` | start |
| B | `0.3333` | 10 of 30 |
| C | `0.6667` | 20 of 30 |
| D | `1` | end |

[lineLocate](lineLocate.md) gives the position of a point, and [lineSubstring](lineSubstring.md) uses positions to choose corners.

The position is used only to choose **which part of the street to cut**: the stretch between p1 and p2 (the known numbers defined above). The interpolation ([searchPoint](searchPoint.md)) does not use the positions: it works only on that stretch, measuring its own length.


## How a point is calculated

If the searched number is registered for the year, the API only needs step 1 (to find the street by its name) and returns the registered point, with confidence `1`. If the requested number is not registered but falls between two registered points, the interpolation process follows these steps:

1. `dictionary` writes the abbreviations of the searched street name in full.
2. The route chooses the two known numbers closest to the searched one, with the same parity (even with even, odd with odd): **p1**, the closest lower number, and **p2**, the closest higher number.
3. `lineLocate` finds the position of p1 and of p2 along the street, as a fraction of its length.
4. `lineSubstring` uses those two positions to cut the stretch of the street between p1 and p2. It returns the **intermediate points**: the points of the street drawing that are between p1 and p2 (there can be none). This occurs when a street is digitized in SIG using several connected line segments to represent curves or changes in its alignment.
5. The route builds the line of the stretch: p1, the intermediate points and p2, in this order. From here on, the rest of the street is not used.
6. `searchPoint` places the searched number on this line segment, proportionally to its position between the numbers of p1 and p2.
7. `confidenceRate` calculates the confidence of the point.


### Example: `rua araujo`, number 6, year 1920

The test data of [`files/db`](../../files/db/README.md) has, for 1920, the even numbers 2 and 10 in `rua araujo`. So the searched number 6 is estimated between them. These are the real values of each step:

| Step | What happens | Value |
|---|---|---|
| 1 | `dictionary('rua araujo')` | `rua araujo` (nothing to expand) |
| 2 | p1 is the number 2 and p2 is the number 10 | `POINT(-46.6450279 -23.5466352)` and `POINT(-46.6447343 -23.5456062)` |
| 3 | `lineLocate` of p1 and of p2 | `0.1993` and `0.4353` of the street |
| 4 | `lineSubstring(street, 0.1993, 0.4353)` | one intermediate point between them: `-46.64490 -23.54618` |
| 5 | line of the stretch: p1 → intermediate point → p2 | 3 points, 2 segments (`d1` and `d2`) |
| 6 | `getPoint(line, 2, 10, 6)`: 6 is halfway between 2 and 10, so the point is halfway along the line | `POINT(-46.6448846 -23.5461197)` |
| 7 | `confidenceRateCode` | `0.7501...` |


```
whole street:   start ───────── p1 ───────────── p2 ───────────── end
position:       0              0.1993           0.4353            1
number:                           2               10

stretch used by searchPoint:

             <------ d1 ------> <------ d2 ------>
             p1 ─────────────── ● ─────────────── p2
                                intermediate point

             searched number: 6
             halfway along the combined distance (d1 + d2)
```

This is what the API answers for `/geolocation/rua%20araujo,6,1920/json`: `"name": "Point Geolocated"`, the point above and `"confidence": 0.7501134980314197`. The API returns more decimal digits than the table.

### One segment or several segments? (why `d1`, `d2`, `d3` matter)

A *segment* is one straight piece of the stretch, between two consecutive points ([details](searchPoint.md#how-it-calculates)).

- **One segment** (no intermediate point between p1 and p2): the line is only `p1 → p2`, and the point is the middle of that straight piece.
- **Several segments** (one or more intermediate points): this is the usual case for streets drawn in SIG. Each segment has a length (`d1`, `d2`, `d3`...) and the length of the stretch is their sum:

```
distTotal = d1 + d2 + d3 + ...
```
 

## Geometry format

The controllers read the geometries as text in WKT format, and expect:

- a street (line) as `MULTILINESTRING((x y,x y,...))`, with double parentheses;
- a point as `POINT(x y)`.

In all of them, `x` is the longitude and `y` is the latitude. A vertex is a corner of the line of a street.
