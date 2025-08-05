
# League Videogame PUBG

## Structure

`LeagueVideogamePUBG`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `CurrentVersion` | `String` | Required | **Constraints**: *Pattern*: `^[0-9]+\.[0-9]+\.[0-9]+$` | String getCurrentVersion() | setCurrentVersion(String currentVersion) |
| `Id` | `int` | Required, Constant | **Value**: `20` | int getId() | setId(int id) |
| `Name` | `String` | Required, Constant | **Value**: `"PUBG"` | String getName() | setName(String name) |
| `Slug` | `String` | Required, Constant | **Value**: `"pubg"` | String getSlug() | setSlug(String slug) |

## Example (as JSON)

```json
{
  "current_version": "current_version4",
  "id": 20,
  "name": "PUBG",
  "slug": "pubg"
}
```

