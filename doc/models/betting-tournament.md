
# Betting Tournament

## Structure

`BettingTournament`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `BeginAt` | `LocalDateTime` | Required | - | LocalDateTime getBeginAt() | setBeginAt(LocalDateTime beginAt) |
| `EndAt` | `LocalDateTime` | Required | - | LocalDateTime getEndAt() | setEndAt(LocalDateTime endAt) |
| `Id` | `int` | Required | **Constraints**: `>= 1` | int getId() | setId(int id) |
| `LiveSupported` | `boolean` | Required | Whether live is supported | boolean getLiveSupported() | setLiveSupported(boolean liveSupported) |
| `ModifiedAt` | `LocalDateTime` | Required | - | LocalDateTime getModifiedAt() | setModifiedAt(LocalDateTime modifiedAt) |
| `Name` | `String` | Required | - | String getName() | setName(String name) |
| `Prizepool` | `String` | Required | - | String getPrizepool() | setPrizepool(String prizepool) |
| `SerieId` | `int` | Required | **Constraints**: `>= 1` | int getSerieId() | setSerieId(int serieId) |
| `Slug` | `String` | Required | **Constraints**: *Minimum Length*: `1`, *Pattern*: `^[a-z0-9_-]+$` | String getSlug() | setSlug(String slug) |
| `Videogame` | [`CurrentVideogameEnum`](../../doc/models/current-videogame-enum.md) | Required | - | CurrentVideogameEnum getVideogame() | setVideogame(CurrentVideogameEnum videogame) |
| `WinnerId` | `Object` | Required | - | Object getWinnerId() | setWinnerId(Object winnerId) |
| `WinnerType` | [`OpponentTypeEnum`](../../doc/models/opponent-type-enum.md) | Required | - | OpponentTypeEnum getWinnerType() | setWinnerType(OpponentTypeEnum winnerType) |

## Example (as JSON)

```json
{
  "begin_at": "2016-03-13T12:52:32.123Z",
  "end_at": "2016-03-13T12:52:32.123Z",
  "id": 154,
  "live_supported": false,
  "modified_at": "2016-03-13T12:52:32.123Z",
  "name": "name4",
  "prizepool": "prizepool4",
  "serie_id": 74,
  "slug": "slug2",
  "videogame": "{\"id\":25,\"name\":\"FIFA\",\"slug\":\"fifa\"}",
  "winner_id": {
    "key1": "val1",
    "key2": "val2"
  },
  "winner_type": "Player"
}
```

