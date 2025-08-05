
# League Videogame Codmw

## Structure

`LeagueVideogameCodmw`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `CurrentVersion` | `String` | Required | **Constraints**: *Pattern*: `^[0-9]+\.[0-9]+\.[0-9]+$` | String getCurrentVersion() | setCurrentVersion(String currentVersion) |
| `Id` | `int` | Required, Constant | **Value**: `23` | int getId() | setId(int id) |
| `Name` | `String` | Required, Constant | **Value**: `"Call of Duty"` | String getName() | setName(String name) |
| `Slug` | `String` | Required, Constant | **Value**: `"cod-mw"` | String getSlug() | setSlug(String slug) |

## Example (as JSON)

```json
{
  "current_version": "current_version8",
  "id": 23,
  "name": "Call of Duty",
  "slug": "cod-mw"
}
```

