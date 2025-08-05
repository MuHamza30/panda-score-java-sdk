
# League Videogame Lo L

## Structure

`LeagueVideogameLoL`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `CurrentVersion` | `String` | Required | **Constraints**: *Pattern*: `^[0-9]+\.[0-9]+\.[0-9]+$` | String getCurrentVersion() | setCurrentVersion(String currentVersion) |
| `Id` | `int` | Required, Constant | **Value**: `1` | int getId() | setId(int id) |
| `Name` | `String` | Required, Constant | **Value**: `"LoL"` | String getName() | setName(String name) |
| `Slug` | `String` | Required, Constant | **Value**: `"league-of-legends"` | String getSlug() | setSlug(String slug) |

## Example (as JSON)

```json
{
  "current_version": "current_version8",
  "id": 1,
  "name": "LoL",
  "slug": "league-of-legends"
}
```

