
# League Videogame Fortnite

## Structure

`LeagueVideogameFortnite`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `CurrentVersion` | `String` | Required | **Constraints**: *Pattern*: `^[0-9]+\.[0-9]+\.[0-9]+$` | String getCurrentVersion() | setCurrentVersion(String currentVersion) |
| `Id` | `int` | Required, Constant | **Value**: `21` | int getId() | setId(int id) |
| `Name` | `String` | Required, Constant | **Value**: `"Fortnite"` | String getName() | setName(String name) |
| `Slug` | `String` | Required, Constant | **Value**: `"fortnite"` | String getSlug() | setSlug(String slug) |

## Example (as JSON)

```json
{
  "current_version": "current_version0",
  "id": 21,
  "name": "Fortnite",
  "slug": "fortnite"
}
```

