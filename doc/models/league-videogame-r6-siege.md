
# League Videogame R6 Siege

## Structure

`LeagueVideogameR6siege`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `CurrentVersion` | `String` | Required | **Constraints**: *Pattern*: `^[0-9]+\.[0-9]+\.[0-9]+$` | String getCurrentVersion() | setCurrentVersion(String currentVersion) |
| `Id` | `int` | Required, Constant | **Value**: `24` | int getId() | setId(int id) |
| `Name` | `String` | Required, Constant | **Value**: `"Rainbow 6 Siege"` | String getName() | setName(String name) |
| `Slug` | `String` | Required, Constant | **Value**: `"r6-siege"` | String getSlug() | setSlug(String slug) |

## Example (as JSON)

```json
{
  "current_version": "current_version4",
  "id": 24,
  "name": "Rainbow 6 Siege",
  "slug": "r6-siege"
}
```

