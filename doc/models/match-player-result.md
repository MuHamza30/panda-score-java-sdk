
# Match Player Result

## Structure

`MatchPlayerResult`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `PlayerId` | `int` | Required | **Constraints**: `>= 1` | int getPlayerId() | setPlayerId(int playerId) |
| `Score` | `int` | Required | **Constraints**: `>= 0` | int getScore() | setScore(int score) |

## Example (as JSON)

```json
{
  "player_id": 82,
  "score": 228
}
```

