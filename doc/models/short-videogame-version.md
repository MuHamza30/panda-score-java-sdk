
# Short Videogame Version

## Structure

`ShortVideogameVersion`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Current` | `boolean` | Required | Whether this videogame version is current | boolean getCurrent() | setCurrent(boolean current) |
| `Name` | `String` | Required | **Constraints**: *Pattern*: `^[0-9]+\.[0-9]+\.[0-9]+$` | String getName() | setName(String name) |

## Example (as JSON)

```json
{
  "current": false,
  "name": "name0"
}
```

