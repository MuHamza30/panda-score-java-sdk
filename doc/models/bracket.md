
# Bracket

## Structure

`Bracket`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `BeginAt` | `LocalDateTime` | Required | - | LocalDateTime getBeginAt() | setBeginAt(LocalDateTime beginAt) |
| `DetailedStats` | `boolean` | Required | Whether the match offers full stats | boolean getDetailedStats() | setDetailedStats(boolean detailedStats) |
| `Draw` | `boolean` | Required | Whether result of the match is a draw | boolean getDraw() | setDraw(boolean draw) |
| `EndAt` | `LocalDateTime` | Required | - | LocalDateTime getEndAt() | setEndAt(LocalDateTime endAt) |
| `Forfeit` | `boolean` | Required | Whether match was forfeited | boolean getForfeit() | setForfeit(boolean forfeit) |
| `GameAdvantage` | `Object` | Required | - | Object getGameAdvantage() | setGameAdvantage(Object gameAdvantage) |
| `Games` | [`List<Game>`](../../doc/models/game.md) | Required | - | List<Game> getGames() | setGames(List<Game> games) |
| `Id` | `int` | Required | **Constraints**: `>= 1` | int getId() | setId(int id) |
| `Live` | [`MatchLive`](../../doc/models/match-live.md) | Required | - | MatchLive getLive() | setLive(MatchLive live) |
| `LiveEmbedUrl` | `String` | Required | - | String getLiveEmbedUrl() | setLiveEmbedUrl(String liveEmbedUrl) |
| `MatchType` | [`MatchTypeEnum`](../../doc/models/match-type-enum.md) | Required | - | MatchTypeEnum getMatchType() | setMatchType(MatchTypeEnum matchType) |
| `ModifiedAt` | `LocalDateTime` | Required | - | LocalDateTime getModifiedAt() | setModifiedAt(LocalDateTime modifiedAt) |
| `Name` | `String` | Required | - | String getName() | setName(String name) |
| `NumberOfGames` | `int` | Required | Number of games<br><br>**Constraints**: `>= 0` | int getNumberOfGames() | setNumberOfGames(int numberOfGames) |
| `OfficialStreamUrl` | `String` | Required | - | String getOfficialStreamUrl() | setOfficialStreamUrl(String officialStreamUrl) |
| `Opponents` | [`List<Opponent>`](../../doc/models/opponent.md) | Required | - | List<Opponent> getOpponents() | setOpponents(List<Opponent> opponents) |
| `OriginalScheduledAt` | `LocalDateTime` | Required | - | LocalDateTime getOriginalScheduledAt() | setOriginalScheduledAt(LocalDateTime originalScheduledAt) |
| `PreviousMatches` | [`List<PreviousMatch>`](../../doc/models/previous-match.md) | Required | - | List<PreviousMatch> getPreviousMatches() | setPreviousMatches(List<PreviousMatch> previousMatches) |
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
  "games": [
    {
      "begin_at": "2016-03-13T12:52:32.123Z",
      "complete": false,
      "detailed_stats": false,
      "end_at": "2016-03-13T12:52:32.123Z",
      "finished": false,
      "forfeit": false,
      "id": 234,
      "length": 218,
      "match_id": 58,
      "position": 86,
      "status": "finished",
      "video_url": "video_url8",
      "winner": {
        "id": {
          "key1": "val1",
          "key2": "val2"
        },
        "type": "Player"
      },
      "winner_type": "Player"
    }
  ],
  "id": 6,
  "live": {
    "opens_at": "2016-03-13T12:52:32.123Z",
    "supported": false,
    "url": "url2"
  },
  "live_embed_url": "live_embed_url2",
  "match_type": "first_to",
  "modified_at": "2016-03-13T12:52:32.123Z",
  "name": "name4",
  "number_of_games": 222,
  "official_stream_url": "official_stream_url8",
  "opponents": [
    {
      "opponent": {
        "birth_year": 56.1,
        "birthday": "birthday0",
        "first_name": "first_name0",
        "hometown": "hometown4",
        "id": 46,
        "image_url": "image_url6",
        "last_name": "last_name8",
        "name": "name0",
        "nationality": "nationality8",
        "role": "role6",
        "slug": "slug6"
      },
      "type": "Player"
    }
  ],
  "original_scheduled_at": "2016-03-13T12:52:32.123Z",
  "previous_matches": [
    {
      "match_id": 8,
      "type": "loser"
    }
  ],
  "scheduled_at": "2016-03-13T12:52:32.123Z",
  "slug": "slug2",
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
  "tournament_id": 96,
  "winner_id": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

