
# Betting Game

## Structure

`BettingGame`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `BeginAt` | `Object` | Optional | - | Object getBeginAt() | setBeginAt(Object beginAt) |
| `Complete` | `Boolean` | Optional | Whether game data are complete and won't change | Boolean getComplete() | setComplete(Boolean complete) |
| `DetailedStats` | `Boolean` | Optional | Whether the game offers full stats | Boolean getDetailedStats() | setDetailedStats(Boolean detailedStats) |
| `EndAt` | `Object` | Optional | - | Object getEndAt() | setEndAt(Object endAt) |
| `Finished` | `Boolean` | Optional | Whether game is finished | Boolean getFinished() | setFinished(Boolean finished) |
| `Forfeit` | `Boolean` | Optional | Whether game is forfeit | Boolean getForfeit() | setForfeit(Boolean forfeit) |
| `GameRoundTeams` | `Object` | Optional | - | Object getGameRoundTeams() | setGameRoundTeams(Object gameRoundTeams) |
| `Id` | `Integer` | Optional | **Constraints**: `>= 1` | Integer getId() | setId(Integer id) |
| `Length` | `Object` | Optional | - | Object getLength() | setLength(Object length) |
| `Map` | [`CSGOMap`](../../doc/models/csgo-map.md) | Optional | - | CSGOMap getMap() | setMap(CSGOMap map) |
| `MatchId` | `Integer` | Optional | **Constraints**: `>= 1` | Integer getMatchId() | setMatchId(Integer matchId) |
| `NumberOfRounds` | `Integer` | Optional | **Constraints**: `>= 0` | Integer getNumberOfRounds() | setNumberOfRounds(Integer numberOfRounds) |
| `Position` | `Integer` | Optional | **Constraints**: `>= 1` | Integer getPosition() | setPosition(Integer position) |
| `Status` | [`GameStatusEnum`](../../doc/models/game-status-enum.md) | Optional | - | GameStatusEnum getStatus() | setStatus(GameStatusEnum status) |
| `VideoUrl` | `Object` | Optional | - | Object getVideoUrl() | setVideoUrl(Object videoUrl) |
| `Winner` | [`GameWinner1`](../../doc/models/game-winner-1.md) | Optional | - | GameWinner1 getWinner() | setWinner(GameWinner1 winner) |
| `WinnerType` | `Object` | Optional | - | Object getWinnerType() | setWinnerType(Object winnerType) |
| `GameTeams` | `Object` | Optional | - | Object getGameTeams() | setGameTeams(Object gameTeams) |

## Example (as JSON)

```json
{
  "begin_at": {
    "key1": "val1",
    "key2": "val2"
  },
  "complete": false,
  "detailed_stats": false,
  "end_at": {
    "key1": "val1",
    "key2": "val2"
  },
  "finished": false
}
```

