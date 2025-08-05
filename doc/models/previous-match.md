
# Previous Match

## Structure

`PreviousMatch`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `MatchId` | `int` | Required | **Constraints**: `>= 1` | int getMatchId() | setMatchId(int matchId) |
| `Type` | [`PreviousMatchTypeEnum`](../../doc/models/previous-match-type-enum.md) | Required | - | PreviousMatchTypeEnum getType() | setType(PreviousMatchTypeEnum type) |

## Example (as JSON)

```json
{
  "match_id": 46,
  "type": "loser"
}
```

