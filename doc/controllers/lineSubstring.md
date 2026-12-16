[← Controllers](README.md)

## lineSubstring

**In one sentence:** gets the corners (vertices) of a street that are between two positions along it.

File: `controllers/lineSubstring.js`. Function: `lineSubstring(street, startfraction, endfraction)`.

### Input

- `street`: the geometry of the street, as `MULTILINESTRING((x y,x y,...))`;
- `startfraction`: where the part starts, as a fraction of the length of the street (for example `0.1`);
- `endfraction`: where the part ends, as a fraction of the length of the street (for example `0.6`). It must be greater than `startfraction`.

### Output

A text with the coordinates of the vertices between the two fractions, separated by commas. The text always ends with a comma. When there is no vertex between the two fractions, it is just `,`.

### Example

```javascript
const street = 'MULTILINESTRING((0 0,10 0,20 0,30 0,40 0))';

lineSubstring(street, 0.1, 0.6)   // '10 0,20 0,'
lineSubstring(street, 0.1, 0.2)   // ','
lineSubstring(street, 0.1, 0.5)   // '10 0,'   (the end is exactly on the vertex `20 0`, which is not included)
lineSubstring(street, 0.25, 0.6)  // '20 0,'   (the start is exactly on the vertex `10 0`, which is not included)
```

### Notes

- Only the vertices **between** the two positions are returned. A vertex that is exactly at the start or at the end is not included, because [Geolocation](../api/geolocation.md) adds the known points p1 and p2 to the line.

### Where it is used

Step 4 of [How a point is calculated](README.md#how-a-point-is-calculated): it gets the vertices of the street between p1 and p2, so that the estimated point follows the shape of the street. The positions come from [lineLocate](lineLocate.md).
