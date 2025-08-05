
# Search Over Teams

## Structure

`SearchOverTeams`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Acronym` | `String` | Optional | - | String getAcronym() | setAcronym(String acronym) |
| `Location` | `String` | Optional | The team's organization location | String getLocation() | setLocation(String location) |
| `Name` | `String` | Optional | - | String getName() | setName(String name) |
| `Slug` | `String` | Optional | **Constraints**: *Minimum Length*: `1`, *Pattern*: `^[a-z0-9_-]+$` | String getSlug() | setSlug(String slug) |

## Example (as JSON)

```json
{
  "acronym": "acronym0",
  "location": "location2",
  "name": "name8",
  "slug": "slug8"
}
```

