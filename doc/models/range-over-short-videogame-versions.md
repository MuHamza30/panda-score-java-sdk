
# Range Over Short Videogame Versions

## Structure

`RangeOverShortVideogameVersions`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Current` | `List<Boolean>` | Optional | **Constraints**: *Minimum Items*: `2`, *Maximum Items*: `2` | List<Boolean> getCurrent() | setCurrent(List<Boolean> current) |
| `Name` | `List<String>` | Optional | **Constraints**: *Minimum Items*: `2`, *Maximum Items*: `2`, *Pattern*: `^[0-9]+\.[0-9]+\.[0-9]+$` | List<String> getName() | setName(List<String> name) |

## Example (as JSON)

```json
{
  "current": [
    true,
    false,
    true
  ],
  "name": [
    "name6",
    "name7"
  ]
}
```

