[← Controllers](README.md)

## lineMerge

**In one sentence:** converts a `MULTILINESTRING` into a `LINESTRING`.

File: `controllers/lineMerge.js`. Function: `lineMerge(line)`.

### Input

- `line`: the geometry of the street, as `MULTILINESTRING((x y,x y,...))`.

### Output

A text with the geometry as `LINESTRING(x y,x y,...)`.

### Example

```javascript
lineMerge('MULTILINESTRING((0 0,10 0))')   // 'LINESTRING(0 0,10 0)'
```
