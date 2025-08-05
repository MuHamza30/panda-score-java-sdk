
# Betting CSGO Game

## Structure

`BettingCSGOGame`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `BeginAt` | `LocalDateTime` | Required | - | LocalDateTime getBeginAt() | setBeginAt(LocalDateTime beginAt) |
| `Complete` | `boolean` | Required | Whether game data are complete and won't change | boolean getComplete() | setComplete(boolean complete) |
| `DetailedStats` | `boolean` | Required | Whether the game offers full stats | boolean getDetailedStats() | setDetailedStats(boolean detailedStats) |
| `EndAt` | `LocalDateTime` | Required | - | LocalDateTime getEndAt() | setEndAt(LocalDateTime endAt) |
| `Finished` | `boolean` | Required | Whether game is finished | boolean getFinished() | setFinished(boolean finished) |
| `Forfeit` | `boolean` | Required | Whether game is forfeit | boolean getForfeit() | setForfeit(boolean forfeit) |
| `GameRoundTeams` | `Object` | Required | - | Object getGameRoundTeams() | setGameRoundTeams(Object gameRoundTeams) |
| `Id` | `int` | Required | **Constraints**: `>= 1` | int getId() | setId(int id) |
| `Length` | `Integer` | Required | **Constraints**: `>= 0` | Integer getLength() | setLength(Integer length) |
| `Map` | [`CSGOMap`](../../doc/models/csgo-map.md) | Required | - | CSGOMap getMap() | setMap(CSGOMap map) |
| `MatchId` | `int` | Required | **Constraints**: `>= 1` | int getMatchId() | setMatchId(int matchId) |
| `NumberOfRounds` | `Integer` | Required | **Constraints**: `>= 0` | Integer getNumberOfRounds() | setNumberOfRounds(Integer numberOfRounds) |
| `Position` | `int` | Required | **Constraints**: `>= 1` | int getPosition() | setPosition(int position) |
| `Status` | [`GameStatusEnum`](../../doc/models/game-status-enum.md) | Required | - | GameStatusEnum getStatus() | setStatus(GameStatusEnum status) |
| `VideoUrl` | `String` | Required | - | String getVideoUrl() | setVideoUrl(String videoUrl) |
| `Winner` | [`GameWinner`](../../doc/models/game-winner.md) | Required | - | GameWinner getWinner() | setWinner(GameWinner winner) |
| `WinnerType` | [`OpponentTypeEnum`](../../doc/models/opponent-type-enum.md) | Required | - | OpponentTypeEnum getWinnerType() | setWinnerType(OpponentTypeEnum winnerType) |

## Example (as JSON)

```json
{
  "begin_at": "2016-03-13T12:52:32.123Z",
  "complete": false,
  "detailed_stats": false,
  "end_at": "2016-03-13T12:52:32.123Z",
  "finished": false,
  "forfeit": false,
  "game_round_teams": {
    "key1": "val1",
    "key2": "val2"
  },
  "id": 48,
  "length": 226,
  "map": {
    "id": 170,
    "image_url": "image_url4",
    "name": "name8"
  },
  "match_id": 66,
  "number_of_rounds": 182,
  "position": 78,
  "status": "finished",
  "video_url": "video_url6",
  "winner": {
    "id": {
      "key1": "val1",
      "key2": "val2"
    },
    "type": "Player"
  },
  "winner_type": "Player"
}
```

