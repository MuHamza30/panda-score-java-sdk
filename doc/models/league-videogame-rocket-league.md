
# League Videogame Rocket League

## Structure

`LeagueVideogameRocketLeague`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `CurrentVersion` | `String` | Required | **Constraints**: *Pattern*: `^[0-9]+\.[0-9]+\.[0-9]+$` | String getCurrentVersion() | setCurrentVersion(String currentVersion) |
| `Id` | `int` | Required, Constant | **Value**: `22` | int getId() | setId(int id) |
| `Name` | `String` | Required, Constant | **Value**: `"Rocket League"` | String getName() | setName(String name) |
| `Slug` | `String` | Required, Constant | **Value**: `"rl"` | String getSlug() | setSlug(String slug) |

## Example (as JSON)

```json
{
  "current_version": "current_version4",
  "id": 22,
  "name": "Rocket League",
  "slug": "rl"
}
```

