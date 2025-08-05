
# Betting Base Tournament

## Structure

`BettingBaseTournament`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `BeginAt` | `LocalDateTime` | Required | - | LocalDateTime getBeginAt() | setBeginAt(LocalDateTime beginAt) |
| `EndAt` | `LocalDateTime` | Required | - | LocalDateTime getEndAt() | setEndAt(LocalDateTime endAt) |
| `Id` | `int` | Required | **Constraints**: `>= 1` | int getId() | setId(int id) |
| `LeagueId` | `int` | Required | **Constraints**: `>= 1` | int getLeagueId() | setLeagueId(int leagueId) |
| `LiveSupported` | `boolean` | Required | Whether live is supported | boolean getLiveSupported() | setLiveSupported(boolean liveSupported) |
| `ModifiedAt` | `LocalDateTime` | Required | - | LocalDateTime getModifiedAt() | setModifiedAt(LocalDateTime modifiedAt) |
| `Name` | `String` | Required | - | String getName() | setName(String name) |
| `Prizepool` | `String` | Required | - | String getPrizepool() | setPrizepool(String prizepool) |
| `Slug` | `String` | Required | **Constraints**: *Minimum Length*: `1`, *Pattern*: `^[a-z0-9_-]+$` | String getSlug() | setSlug(String slug) |
| `WinnerId` | `Object` | Required | - | Object getWinnerId() | setWinnerId(Object winnerId) |
| `WinnerType` | [`OpponentTypeEnum`](../../doc/models/opponent-type-enum.md) | Required | - | OpponentTypeEnum getWinnerType() | setWinnerType(OpponentTypeEnum winnerType) |

## Example (as JSON)

```json
{
  "begin_at": "2016-03-13T12:52:32.123Z",
  "end_at": "2016-03-13T12:52:32.123Z",
  "id": 142,
  "league_id": 94,
  "live_supported": false,
  "modified_at": "2016-03-13T12:52:32.123Z",
  "name": "name8",
  "prizepool": "prizepool8",
  "slug": "slug2",
  "winner_id": {
    "key1": "val1",
    "key2": "val2"
  },
  "winner_type": "Player"
}
```

