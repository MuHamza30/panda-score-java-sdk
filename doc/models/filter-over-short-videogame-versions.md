
# Filter Over Short Videogame Versions

## Structure

`FilterOverShortVideogameVersions`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Current` | `Boolean` | Optional | Whether this videogame version is current | Boolean getCurrent() | setCurrent(Boolean current) |
| `Name` | `List<String>` | Optional | **Constraints**: *Minimum Items*: `1`, *Pattern*: `^[0-9]+\.[0-9]+\.[0-9]+$` | List<String> getName() | setName(List<String> name) |

## Example (as JSON)

```json
{
  "current": false,
  "name": [
    "name8",
    "name9",
    "name0"
  ]
}
```

