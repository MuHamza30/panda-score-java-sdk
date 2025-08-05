
# League Videogame Valorant

## Structure

`LeagueVideogameValorant`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `CurrentVersion` | `String` | Required | **Constraints**: *Pattern*: `^[0-9]+\.[0-9]+\.[0-9]+$` | String getCurrentVersion() | setCurrentVersion(String currentVersion) |
| `Id` | `int` | Required, Constant | **Value**: `26` | int getId() | setId(int id) |
| `Name` | `String` | Required, Constant | **Value**: `"Valorant"` | String getName() | setName(String name) |
| `Slug` | `String` | Required, Constant | **Value**: `"valorant"` | String getSlug() | setSlug(String slug) |

## Example (as JSON)

```json
{
  "current_version": "current_version8",
  "id": 26,
  "name": "Valorant",
  "slug": "valorant"
}
```

