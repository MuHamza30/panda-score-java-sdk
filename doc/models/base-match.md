
# Base Match

## Structure

`BaseMatch`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `BeginAt` | `LocalDateTime` | Required | - | LocalDateTime getBeginAt() | setBeginAt(LocalDateTime beginAt) |
| `DetailedStats` | `boolean` | Required | Whether the match offers full stats | boolean getDetailedStats() | setDetailedStats(boolean detailedStats) |
| `Draw` | `boolean` | Required | Whether result of the match is a draw | boolean getDraw() | setDraw(boolean draw) |
| `EndAt` | `LocalDateTime` | Required | - | LocalDateTime getEndAt() | setEndAt(LocalDateTime endAt) |
| `Forfeit` | `boolean` | Required | Whether match was forfeited | boolean getForfeit() | setForfeit(boolean forfeit) |
| `GameAdvantage` | `Object` | Required | - | Object getGameAdvantage() | setGameAdvantage(Object gameAdvantage) |
| `Id` | `int` | Required | **Constraints**: `>= 1` | int getId() | setId(int id) |
| `Live` | [`MatchLive`](../../doc/models/match-live.md) | Required | - | MatchLive getLive() | setLive(MatchLive live) |
| `LiveEmbedUrl` | `String` | Required | - | String getLiveEmbedUrl() | setLiveEmbedUrl(String liveEmbedUrl) |
| `MatchType` | [`MatchTypeEnum`](../../doc/models/match-type-enum.md) | Required | - | MatchTypeEnum getMatchType() | setMatchType(MatchTypeEnum matchType) |
| `ModifiedAt` | `LocalDateTime` | Required | - | LocalDateTime getModifiedAt() | setModifiedAt(LocalDateTime modifiedAt) |
| `Name` | `String` | Required | - | String getName() | setName(String name) |
| `NumberOfGames` | `int` | Required | Number of games<br><br>**Constraints**: `>= 0` | int getNumberOfGames() | setNumberOfGames(int numberOfGames) |
| `OfficialStreamUrl` | `String` | Required | - | String getOfficialStreamUrl() | setOfficialStreamUrl(String officialStreamUrl) |
| `OriginalScheduledAt` | `LocalDateTime` | Required | - | LocalDateTime getOriginalScheduledAt() | setOriginalScheduledAt(LocalDateTime originalScheduledAt) |
| `Rescheduled` | `Boolean` | Required | - | Boolean getRescheduled() | setRescheduled(Boolean rescheduled) |
| `ScheduledAt` | `LocalDateTime` | Required | - | LocalDateTime getScheduledAt() | setScheduledAt(LocalDateTime scheduledAt) |
| `Slug` | `String` | Required | **Constraints**: *Minimum Length*: `1`, *Pattern*: `^[ a-zA-Z0-9_-]+$` | String getSlug() | setSlug(String slug) |
| `Status` | [`MatchStatusEnum`](../../doc/models/match-status-enum.md) | Required | - | MatchStatusEnum getStatus() | setStatus(MatchStatusEnum status) |
| `Streams` | [`MatchLocalizedStreams`](../../doc/models/match-localized-streams.md) | Required | - | MatchLocalizedStreams getStreams() | setStreams(MatchLocalizedStreams streams) |
| `StreamsList` | [`List<Stream>`](../../doc/models/stream.md) | Required | - | List<Stream> getStreamsList() | setStreamsList(List<Stream> streamsList) |
| `TournamentId` | `int` | Required | **Constraints**: `>= 1` | int getTournamentId() | setTournamentId(int tournamentId) |
| `WinnerId` | `Object` | Required | - | Object getWinnerId() | setWinnerId(Object winnerId) |

## Example (as JSON)

```json
{
  "begin_at": "2016-03-13T12:52:32.123Z",
  "detailed_stats": false,
  "draw": false,
  "end_at": "2016-03-13T12:52:32.123Z",
  "forfeit": false,
  "game_advantage": {
    "key1": "val1",
    "key2": "val2"
  },
  "id": 174,
  "live": {
    "opens_at": "2016-03-13T12:52:32.123Z",
    "supported": false,
    "url": "url2"
  },
  "live_embed_url": "live_embed_url0",
  "match_type": "first_to",
  "modified_at": "2016-03-13T12:52:32.123Z",
  "name": "name2",
  "number_of_games": 134,
  "official_stream_url": "official_stream_url6",
  "original_scheduled_at": "2016-03-13T12:52:32.123Z",
  "rescheduled": false,
  "scheduled_at": "2016-03-13T12:52:32.123Z",
  "slug": "slug4",
  "status": "finished",
  "streams": {
    "english": {
      "embed_url": "embed_url4",
      "raw_url": "raw_url4"
    },
    "official": {
      "embed_url": "embed_url8",
      "raw_url": "raw_url8"
    },
    "russian": {
      "embed_url": "embed_url0",
      "raw_url": "raw_url0"
    }
  },
  "streams_list": [
    {
      "embed_url": "embed_url2",
      "language": "km",
      "main": false,
      "official": false,
      "raw_url": "raw_url2"
    }
  ],
  "tournament_id": 8,
  "winner_id": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

