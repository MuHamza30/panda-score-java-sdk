
# Match Result

## Structure

`MatchResult`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Score` | `Integer` | Optional | **Constraints**: `>= 0` | Integer getScore() | setScore(Integer score) |
| `TeamId` | `Integer` | Optional | **Constraints**: `>= 1` | Integer getTeamId() | setTeamId(Integer teamId) |
| `PlayerId` | `Integer` | Optional | **Constraints**: `>= 1` | Integer getPlayerId() | setPlayerId(Integer playerId) |

## Example (as JSON)

```json
{
  "score": 122,
  "team_id": 46,
  "player_id": 68
}
```

