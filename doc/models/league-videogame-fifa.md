
# League Videogame Fifa

## Structure

`LeagueVideogameFifa`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `CurrentVersion` | `String` | Required | **Constraints**: *Pattern*: `^[0-9]+\.[0-9]+\.[0-9]+$` | String getCurrentVersion() | setCurrentVersion(String currentVersion) |
| `Id` | `int` | Required, Constant | **Value**: `25` | int getId() | setId(int id) |
| `Name` | `String` | Required, Constant | **Value**: `"FIFA"` | String getName() | setName(String name) |
| `Slug` | `String` | Required, Constant | **Value**: `"fifa"` | String getSlug() | setSlug(String slug) |

## Example (as JSON)

```json
{
  "current_version": "current_version4",
  "id": 25,
  "name": "FIFA",
  "slug": "fifa"
}
```

