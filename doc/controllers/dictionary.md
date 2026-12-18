[← Controllers](README.md)

## dictionary

**In one sentence:** writes the abbreviations of a street name in full, so that the name typed by the user matches the name stored in the database.

File: `controllers/dictionary.js`. Function: `dictionary(streetName)`.

### Input

- `streetName`: the name of the street, as text in lowercase (for example `av. paulista`).

### Output

A text with the abbreviations replaced.

### Example

```javascript
dictionary('av. paulista')       // 'avenida paulista'
dictionary('r. augusta')         // 'rua augusta'
dictionary('cap. mor gouveia')   // 'capitao mor gouveia'
```

### Abbreviations

| Written | Becomes |
|---|---|
| `r.` | `rua` |
| `a.`,  `av.`, ` `avn.` | `avenida` |
| `cap.` | `capitao` |
| `11` | `onze` |
| `15` | `quinze` |

### Notes

- The text is read word by word. Only a word that is exactly equal to an abbreviation is replaced.
- Spaces at the start or at the end of the name are kept, so they make the name different from the one stored in the database.

### Where it is used

Step 1 of [How a point is calculated](README.md#how-a-point-is-calculated), over the street name sent in the URL of [Geolocation](../api/geolocation.md).
