
# Match Player Opponents Object

## Structure

`MatchPlayerOpponentsObject`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `OpponentType` | `String` | Required, Constant | **Value**: `"Player"` | String getOpponentType() | setOpponentType(String opponentType) |
| `Opponents` | [`List<MatchOpponentBasePlayer>`](../../doc/models/match-opponent-base-player.md) | Required | A list of players | List<MatchOpponentBasePlayer> getOpponents() | setOpponents(List<MatchOpponentBasePlayer> opponents) |

## Example (as JSON)

```json
{
  "opponent_type": "Player",
  "opponents": [
    {
      "birth_year": 172.54,
      "birthday": "birthday6",
      "current_videogame": "{\"id\":4,\"name\":\"Dota 2\",\"slug\":\"dota-2\"}",
      "first_name": "first_name6",
      "hometown": "hometown0",
      "id": 178,
      "image_url": "image_url2",
      "last_name": "last_name4",
      "name": "name6",
      "nationality": "nationality4",
      "role": "role0",
      "slug": "slug0"
    }
  ]
}
```

