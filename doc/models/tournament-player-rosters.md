
# Tournament Player Rosters

Rosters for a tournament with player participants

## Structure

`TournamentPlayerRosters`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Rosters` | [`List<Player>`](../../doc/models/player.md) | Required | - | List<Player> getRosters() | setRosters(List<Player> rosters) |
| `Type` | `String` | Required, Constant | **Value**: `"Player"` | String getType() | setType(String type) |

## Example (as JSON)

```json
{
  "rosters": [
    {
      "birth_year": 22.22,
      "birthday": "birthday8",
      "current_team": {
        "acronym": "acronym0",
        "id": 154,
        "image_url": "image_url4",
        "location": "location2",
        "modified_at": "2016-03-13T12:52:32.123Z",
        "name": "name8",
        "slug": "slug2"
      },
      "current_videogame": "{\"id\":1,\"name\":\"LoL\",\"slug\":\"league-of-legends\"}",
      "first_name": "first_name8",
      "hometown": "hometown2",
      "id": 106,
      "image_url": "image_url4",
      "last_name": "last_name6",
      "name": "name8",
      "nationality": "nationality6",
      "role": "role2",
      "slug": "slug2"
    }
  ],
  "type": "Player"
}
```

