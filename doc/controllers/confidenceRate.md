[← Controllers](README.md)

## confidenceRate

**In one sentence:** calculates how reliable an estimated point is.

File: `controllers/confidenceRate.js`.

### confidenceRateCode(p1, p2, year)

#### Input

- `p1`: the coordinates of the first known point, as an array `[x, y]` (longitude and latitude);
- `p2`: the coordinates of the second known point, as an array `[x, y]`;
- `year`: the year of the searched address.

#### Output

A number, the confidence of the point.

#### Example

```javascript
confidenceRateCode([-46.64, -23.55], [-46.63, -23.54], 1930)   // 0.875...
```

#### Notes

- The value is calculated from the year and from the distance between the known points and a fixed point, in the center of São Paulo (`-46.63617, -23.54360`), considering the period from 1860 to 1940.
- The confidence of an exact match (`1`) and of an extrapolation (`0`) are defined in `routes/index.js`, not by this function.

### confidenceRateLocate(year)

It always returns `1`. It is not used by the API.

### Where it is used

Step 7 of [How a point is calculated](README.md#how-a-point-is-calculated), only for the points obtained by interpolation ([Geolocation](../api/geolocation.md)).
