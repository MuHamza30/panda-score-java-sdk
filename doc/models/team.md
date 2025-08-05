
# Team

## Structure

`Team`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Acronym` | `String` | Required | - | String getAcronym() | setAcronym(String acronym) |
| `CurrentVideogame` | [`CurrentVideogameEnum`](../../doc/models/current-videogame-enum.md) | Required | - | CurrentVideogameEnum getCurrentVideogame() | setCurrentVideogame(CurrentVideogameEnum currentVideogame) |
| `Id` | `int` | Required | **Constraints**: `>= 1` | int getId() | setId(int id) |
| `ImageUrl` | `String` | Required | - | String getImageUrl() | setImageUrl(String imageUrl) |
| `Location` | `String` | Required | - | String getLocation() | setLocation(String location) |
| `ModifiedAt` | `LocalDateTime` | Required | - | LocalDateTime getModifiedAt() | setModifiedAt(LocalDateTime modifiedAt) |
| `Name` | `String` | Required | - | String getName() | setName(String name) |
| `Players` | [`List<BasePlayer>`](../../doc/models/base-player.md) | Required | - | List<BasePlayer> getPlayers() | setPlayers(List<BasePlayer> players) |
| `Slug` | `String` | Required | **Constraints**: *Minimum Length*: `1`, *Pattern*: `^[a-z0-9_-]+$` | String getSlug() | setSlug(String slug) |

## Example (as JSON)

```json
{
  "acronym": "acronym6",
  "current_videogame": "{\"id\":23,\"name\":\"Call of Duty\",\"slug\":\"cod-mw\"}",
  "id": 24,
  "image_url": "image_url0",
  "location": "location8",
  "modified_at": "2016-03-13T12:52:32.123Z",
  "name": "name4",
  "players": [
    {
      "birth_year": 194.36,
      "birthday": "birthday4",
      "first_name": "first_name4",
      "hometown": "hometown8",
      "id": 44,
      "image_url": "image_url0",
      "last_name": "last_name2",
      "name": "name4",
      "nationality": "nationality2",
      "role": "role2",
      "slug": "slug8"
    }
  ],
  "slug": "slug8"
}
```

