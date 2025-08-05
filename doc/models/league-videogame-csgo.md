
# League Videogame CSGO

## Structure

`LeagueVideogameCSGO`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `CurrentVersion` | `String` | Required | **Constraints**: *Pattern*: `^[0-9]+\.[0-9]+\.[0-9]+$` | String getCurrentVersion() | setCurrentVersion(String currentVersion) |
| `Id` | `int` | Required, Constant | **Value**: `3` | int getId() | setId(int id) |
| `Name` | `String` | Required, Constant | **Value**: `"CS:GO"` | String getName() | setName(String name) |
| `Slug` | `String` | Required, Constant | **Value**: `"cs-go"` | String getSlug() | setSlug(String slug) |

## Example (as JSON)

```json
{
  "current_version": "current_version0",
  "id": 3,
  "name": "CS:GO",
  "slug": "cs-go"
}
```

