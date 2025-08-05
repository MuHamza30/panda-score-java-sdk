
# Match Team Opponents Object

## Structure

`MatchTeamOpponentsObject`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `OpponentType` | `String` | Required, Constant | **Value**: `"Team"` | String getOpponentType() | setOpponentType(String opponentType) |
| `Opponents` | [`List<Team>`](../../doc/models/team.md) | Required | A list of teams | List<Team> getOpponents() | setOpponents(List<Team> opponents) |

## Example (as JSON)

```json
{
  "opponent_type": "Team",
  "opponents": [
    {
      "acronym": "acronym8",
      "current_videogame": "{\"id\":4,\"name\":\"Dota 2\",\"slug\":\"dota-2\"}",
      "id": 178,
      "image_url": "image_url2",
      "location": "location0",
      "modified_at": "2016-03-13T12:52:32.123Z",
      "name": "name6",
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
      "slug": "slug0"
    }
  ]
}
```

