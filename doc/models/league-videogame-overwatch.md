
# League Videogame Overwatch

## Structure

`LeagueVideogameOverwatch`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `CurrentVersion` | `String` | Required | **Constraints**: *Pattern*: `^[0-9]+\.[0-9]+\.[0-9]+$` | String getCurrentVersion() | setCurrentVersion(String currentVersion) |
| `Id` | `int` | Required, Constant | **Value**: `14` | int getId() | setId(int id) |
| `Name` | `String` | Required, Constant | **Value**: `"Overwatch"` | String getName() | setName(String name) |
| `Slug` | `String` | Required, Constant | **Value**: `"ow"` | String getSlug() | setSlug(String slug) |

## Example (as JSON)

```json
{
  "current_version": "current_version8",
  "id": 14,
  "name": "Overwatch",
  "slug": "ow"
}
```

