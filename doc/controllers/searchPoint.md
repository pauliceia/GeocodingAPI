[← Controllers](README.md)

## searchPoint

**In one sentence:** places a searched number on a line, between two known numbers, proportionally to the distance between the numbers.

File: `controllers/searchPoint.js`. Function: `getPoint(geometry, nf, nl, num)`.

### Input

- `geometry`: the line of the stretch from p1 to p2, as `MULTILINESTRING((x y,x y,...))`;
- `nf`: the number of the first known point (p1), an integer;
- `nl`: the number of the last known point (p2), an integer;
- `num`: the searched number, an integer.

### Output

An object with two keys:

- `point`: the coordinates of the point as a text `"x y"`, or `null` when there is an error;
- `error`: `null` when everything is right, or the text of the error.

### How it calculates

The line is made of one or more **segments**: straight pieces between two consecutive points of the line. It is only the stretch between p1 and p2, so the lengths below are those of the stretch, not of the whole street. The function walks along the segments from p1, a distance proportional to the numbers:

1. **Length of each segment.** It measures every segment (`d1`, `d2`, `d3`...) and keeps the lengths in the array `distances`. Their sum is `distTotal = d1 + d2 + d3 + ...`. With a single segment, `distTotal` is just `d1`.
2. **Distance to walk.** `distDesired = distTotal × (num - nf) / (nl - nf)`. The fraction `(num - nf) / (nl - nf)` says how far `num` is between `nf` and `nl`, and it is applied to the length of the whole line.
3. **Segment of the point.** `getInterval` adds `d1`, `d2`, `d3`... one by one and stops at the first segment where the sum reaches `distDesired`. That segment contains the point.
4. **Position inside the segment.** `getRes` subtracts from `distDesired` the length of the segments before it, and divides by the length of that segment. The result is how far the point is inside it, from 0 (its first point) to 1 (its last point). With that fraction it moves from the first point of the segment towards the last one, in `x` and in `y`.

Taking the middle of p1 and p2 in a straight line would put the point off the street whenever there is a bend. That is why the walk follows the segments.

Example: `rua araujo`, number 30 between 10 and 44, year 1920

The stretch between p1 (number 10) and p2 (number 44) has three intermediate points, so four segments. Lengths in units of 0.0001 degree (about 10 meters):

| Segment | From → to | Length |
|---|---|---|
| d1 | p1 (number 10) → intermediate point 1 | 7.438 |
| d2 | intermediate point 1 → intermediate point 2 | 10.002 |
| d3 | intermediate point 2 → intermediate point 3 | 0.413 |
| d4 | intermediate point 3 → p2 (number 44) | 1.013 |
| `distTotal` | `d1 + d2 + d3 + d4` | 18.866 |

- Distance to walk: `18.866 × (30 - 10) / (44 - 10) = 11.098`.
- After `d1` the walk is at 7.438 (less than 11.098). After `d2` it would be at 17.440 (more than 11.098), so the point is in `d2`.
- Inside `d2`: `(11.098 - 7.438) / 10.002 = 0.366` of the way.
- Result: `POINT(-46.6444241 -23.5445407)`.

The same calculation with two segments (number 6 between 2 and 10) is the example of the [overview](README.md#example-rua-araujo-number-6-year-1920): `d1 = 4.707`, `d2 = 5.994`, `distTotal = 10.700`, the point is in `d2`, at 0.107 of it.

### Example

```javascript
const line = 'MULTILINESTRING((0 0,10 0,10 10,20 10))';

getPoint(line, 100, 200, 110)   // { point: '3 0', error: null }
getPoint(line, 100, 200, 125)   // { point: '7.5 0', error: null }
getPoint(line, 100, 200, 150)   // { point: '10 5', error: null }
getPoint(line, 100, 200, 190)   // { point: '17 10', error: null }
getPoint(line, 100, 200, 50)    // { point: '0 0', error: null }
getPoint('', 100, 200, 150)     // { point: null, error: 'coordinates of geometry invalid' }
```

With a line of only one segment, the point is simply the fraction `(num - nf) / (nl - nf)` of that segment:

```javascript
getPoint('MULTILINESTRING((0 0,100 0))', 50, 150, 100)   // { point: '50 0', error: null }
```

### Error messages

| Message | Meaning |
|---|---|
| `nf, nl and num are necessary be integers` | some of the three numbers is not a number |
| `coordinates of geometry invalid` | the geometry is empty or is not in the expected format |

### Where it is used

Step 6 of [How a point is calculated](README.md#how-a-point-is-calculated): it calculates the point of an address that is not registered. The line is the one built in the step 5, from p1 to p2.
