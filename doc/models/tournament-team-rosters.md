
# Tournament Team Rosters

Rosters for a tournament with team participants

## Structure

`TournamentTeamRosters`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Rosters` | [`List<Team>`](../../doc/models/team.md) | Required | A list of teams | List<Team> getRosters() | setRosters(List<Team> rosters) |
| `Type` | `String` | Required, Constant | **Value**: `"Team"` | String getType() | setType(String type) |

## Example (as JSON)

```json
{
  "rosters": [
    {
      "acronym": "acronym0",
      "current_videogame": "{\"id\":1,\"name\":\"LoL\",\"slug\":\"league-of-legends\"}",
      "id": 106,
      "image_url": "image_url4",
      "location": "location2",
      "modified_at": "2016-03-13T12:52:32.123Z",
      "name": "name8",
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
      "slug": "slug2"
    }
  ],
  "type": "Team"
}
```

