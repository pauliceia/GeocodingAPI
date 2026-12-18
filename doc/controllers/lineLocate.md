[← Controllers](README.md)

## lineLocate

**In one sentence:** tells where a point is along a street, as a number from `0` (the start of the street) to `1` (the end).

File: `controllers/lineLocate.js`. Function: `lineLocate(line, point)`.

### Input

- `line`: the geometry of the street, as `MULTILINESTRING((x y,x y,...))`;
- `point`: the geometry of the point, as `POINT(x y)`.

### Output

A number, the position of the point along the street as a fraction of its total length. `0.5` means halfway along the street.

### Example

```javascript
const street = 'MULTILINESTRING((0 0,10 0,20 0))';

lineLocate(street, 'POINT(5 0)')    // 0.25
lineLocate(street, 'POINT(15 0)')   // 0.75
```

### Where it is used

Step 3 of [How a point is calculated](README.md#how-a-point-is-calculated): it finds the position of the two known points (p1 and p2) along the street. The result is then used by [lineSubstring](lineSubstring.md).
