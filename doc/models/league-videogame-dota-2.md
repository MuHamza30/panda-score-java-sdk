
# League Videogame Dota 2

## Structure

`LeagueVideogameDota2`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `CurrentVersion` | `String` | Required | **Constraints**: *Pattern*: `^[0-9]+\.[0-9]+\.[0-9]+$` | String getCurrentVersion() | setCurrentVersion(String currentVersion) |
| `Id` | `int` | Required, Constant | **Value**: `4` | int getId() | setId(int id) |
| `Name` | `String` | Required, Constant | **Value**: `"Dota 2"` | String getName() | setName(String name) |
| `Slug` | `String` | Required, Constant | **Value**: `"dota-2"` | String getSlug() | setSlug(String slug) |

## Example (as JSON)

```json
{
  "current_version": "current_version0",
  "id": 4,
  "name": "Dota 2",
  "slug": "dota-2"
}
```

