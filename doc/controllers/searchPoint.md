[← Controllers](README.md)

## searchPoint

**In one sentence:** places a searched number on a line, between two known numbers, proportionally to the distance between the numbers.

File: `controllers/searchPoint.js`. Function: `getPoint(geometry, nf, nl, num)`.

### Input

- `geometry`: the line from the first to the last known point, as `MULTILINESTRING((x y,x y,...))`;
- `nf`: the number of the first known point (p1), an integer;
- `nl`: the number of the last known point (p2), an integer;
- `num`: the searched number, an integer.

### Output

An object with two keys:

- `point`: the coordinates of the point as a text `"x y"`, or `null` when there is an error;
- `error`: `null` when everything is right, or the text of the error.

### Example

```javascript
const line = 'MULTILINESTRING((0 0,100 0))';

getPoint(line, 50, 150, 100)   // { point: '50 0', error: null }
getPoint(line, 50, 150, 30)    // { point: '0 0', error: null }
getPoint(line, 50, 150, 200)   // { point: '100 0', error: null }
getPoint('', 50, 150, 100)     // { point: null, error: 'coordinates of geometry invalid' }
```

In the first example, `100` is halfway between `50` and `150`, so the point is in the middle of the line.

### Notes

- The point is placed at the fraction `(num - nf) / (nl - nf)` of the length of the line.
- When `num` is lower than `nf`, the first point of the line is returned. When it is higher than `nl`, the last point is returned.

### Error messages

| Message | Meaning |
|---|---|
| `nf, nl and num are necessary be integers` | some of the three numbers is not a number |
| `coordinates of geometry invalid` | the geometry is empty or is not in the expected format |

### Where it is used

Step 6 of [How a point is calculated](README.md#how-a-point-is-calculated): it calculates the point of an address that is not registered. The line is the one built in the step 5, from p1 to p2.
