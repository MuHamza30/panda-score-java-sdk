
# Search Over Short Tournaments

## Structure

`SearchOverShortTournaments`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Name` | `String` | Optional | - | String getName() | setName(String name) |
| `Prizepool` | `String` | Optional | - | String getPrizepool() | setPrizepool(String prizepool) |
| `Slug` | `String` | Optional | **Constraints**: *Minimum Length*: `1`, *Pattern*: `^[a-z0-9_-]+$` | String getSlug() | setSlug(String slug) |
| `WinnerType` | [`OpponentTypeEnum`](../../doc/models/opponent-type-enum.md) | Optional | - | OpponentTypeEnum getWinnerType() | setWinnerType(OpponentTypeEnum winnerType) |

## Example (as JSON)

```json
{
  "name": "name2",
  "prizepool": "prizepool2",
  "slug": "slug6",
  "winner_type": "Player"
}
```

