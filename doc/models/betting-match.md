
# Betting Match

## Structure

`BettingMatch`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `BeginAt` | `LocalDateTime` | Required | - | LocalDateTime getBeginAt() | setBeginAt(LocalDateTime beginAt) |
| `BettingMetadata` | [`BettingMetadata`](../../doc/models/betting-metadata.md) | Required | - | BettingMetadata getBettingMetadata() | setBettingMetadata(BettingMetadata bettingMetadata) |
| `DetailedStats` | `boolean` | Required | Whether the match offers full stats | boolean getDetailedStats() | setDetailedStats(boolean detailedStats) |
| `Draw` | `boolean` | Required | Whether result of the match is a draw | boolean getDraw() | setDraw(boolean draw) |
| `EndAt` | `LocalDateTime` | Required | - | LocalDateTime getEndAt() | setEndAt(LocalDateTime endAt) |
| `Forfeit` | `boolean` | Required | Whether match was forfeited | boolean getForfeit() | setForfeit(boolean forfeit) |
| `GameAdvantage` | `Object` | Required | - | Object getGameAdvantage() | setGameAdvantage(Object gameAdvantage) |
| `Games` | [`List<BettingGame2>`](../../doc/models/containers/betting-game-2.md) | Required | - | List<BettingGame2> getGames() | setGames(List<BettingGame2> games) |
| `Id` | `int` | Required | **Constraints**: `>= 1` | int getId() | setId(int id) |
| `League` | [`BettingLeague`](../../doc/models/betting-league.md) | Required | - | BettingLeague getLeague() | setLeague(BettingLeague league) |
| `LeagueId` | `int` | Required | **Constraints**: `>= 1` | int getLeagueId() | setLeagueId(int leagueId) |
| `Live` | [`MatchLive`](../../doc/models/match-live.md) | Required | - | MatchLive getLive() | setLive(MatchLive live) |
| `LiveEmbedUrl` | `String` | Required | - | String getLiveEmbedUrl() | setLiveEmbedUrl(String liveEmbedUrl) |
| `MatchType` | [`MatchTypeEnum`](../../doc/models/match-type-enum.md) | Required | - | MatchTypeEnum getMatchType() | setMatchType(MatchTypeEnum matchType) |
| `ModifiedAt` | `LocalDateTime` | Required | - | LocalDateTime getModifiedAt() | setModifiedAt(LocalDateTime modifiedAt) |
| `Name` | `String` | Required | - | String getName() | setName(String name) |
| `NumberOfGames` | `int` | Required | Number of games<br><br>**Constraints**: `>= 0` | int getNumberOfGames() | setNumberOfGames(int numberOfGames) |
| `OfficialStreamUrl` | `String` | Required | - | String getOfficialStreamUrl() | setOfficialStreamUrl(String officialStreamUrl) |
| `Opponents` | [`List<Opponent>`](../../doc/models/opponent.md) | Required | - | List<Opponent> getOpponents() | setOpponents(List<Opponent> opponents) |
| `OriginalScheduledAt` | `LocalDateTime` | Required | - | LocalDateTime getOriginalScheduledAt() | setOriginalScheduledAt(LocalDateTime originalScheduledAt) |
| `Rescheduled` | `Boolean` | Required | - | Boolean getRescheduled() | setRescheduled(Boolean rescheduled) |
| `Results` | [`List<MatchResult2>`](../../doc/models/containers/match-result-2.md) | Required | - | List<MatchResult2> getResults() | setResults(List<MatchResult2> results) |
| `ScheduledAt` | `LocalDateTime` | Required | - | LocalDateTime getScheduledAt() | setScheduledAt(LocalDateTime scheduledAt) |
| `Serie` | [`BettingSerie`](../../doc/models/betting-serie.md) | Required | - | BettingSerie getSerie() | setSerie(BettingSerie serie) |
| `SerieId` | `int` | Required | **Constraints**: `>= 1` | int getSerieId() | setSerieId(int serieId) |
| `Slug` | `String` | Required | **Constraints**: *Minimum Length*: `1`, *Pattern*: `^[ a-zA-Z0-9_-]+$` | String getSlug() | setSlug(String slug) |
| `Status` | [`BettingMatchStatusEnum`](../../doc/models/betting-match-status-enum.md) | Required | - | BettingMatchStatusEnum getStatus() | setStatus(BettingMatchStatusEnum status) |
| `Streams` | [`MatchLocalizedStreams`](../../doc/models/match-localized-streams.md) | Required | - | MatchLocalizedStreams getStreams() | setStreams(MatchLocalizedStreams streams) |
| `StreamsList` | [`List<Stream>`](../../doc/models/stream.md) | Required | - | List<Stream> getStreamsList() | setStreamsList(List<Stream> streamsList) |
| `Tournament` | [`BettingBaseTournament`](../../doc/models/betting-base-tournament.md) | Required | - | BettingBaseTournament getTournament() | setTournament(BettingBaseTournament tournament) |
| `TournamentId` | `int` | Required | **Constraints**: `>= 1` | int getTournamentId() | setTournamentId(int tournamentId) |
| `Videogame` | [`CurrentVideogameEnum`](../../doc/models/current-videogame-enum.md) | Required | - | CurrentVideogameEnum getVideogame() | setVideogame(CurrentVideogameEnum videogame) |
| `VideogameVersion` | [`ShortVideogameVersion`](../../doc/models/short-videogame-version.md) | Required | - | ShortVideogameVersion getVideogameVersion() | setVideogameVersion(ShortVideogameVersion videogameVersion) |
| `Winner` | `Object` | Required | - | Object getWinner() | setWinner(Object winner) |
| `WinnerId` | `Object` | Required | - | Object getWinnerId() | setWinnerId(Object winnerId) |

## Example (as JSON)

```json
{
  "begin_at": "2016-03-13T12:52:32.123Z",
  "betting_metadata": {
    "betting_group": {
      "id": 214,
      "name": "name6"
    },
    "blueprint": {
      "id": 56,
      "name": "name4"
    },
    "bookable": false,
    "booked": false,
    "live_available": false,
    "markets_created": false,
    "markets_updated_at": "2016-03-13T12:52:32.123Z",
    "pandascore_reviewed": false,
    "settled": false
  },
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
    },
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
    },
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
  ],
  "id": 58,
  "league": {
    "id": 18,
    "image_url": "image_url4",
    "modified_at": "2016-03-13T12:52:32.123Z",
    "name": "name8",
    "series": [
      {
        "begin_at": "2016-03-13T12:52:32.123Z",
        "description": "description6",
        "end_at": "2016-03-13T12:52:32.123Z",
        "full_name": "full_name0",
        "id": 244,
        "league_id": 196,
        "modified_at": "2016-03-13T12:52:32.123Z",
        "name": "name4",
        "season": "season4",
        "slug": "slug2",
        "tier": "tier6",
        "winner_id": {
          "key1": "val1",
          "key2": "val2"
        },
        "winner_type": "Player",
        "year": 2012
      }
    ],
    "slug": "slug2",
    "url": "url2",
    "videogame": {
      "current_version": "current_version8",
      "id": 1,
      "name": "LoL",
      "slug": "league-of-legends"
    }
  },
  "league_id": 10,
  "live": {
    "opens_at": "2016-03-13T12:52:32.123Z",
    "supported": false,
    "url": "url2"
  },
  "live_embed_url": "live_embed_url6",
  "match_type": "first_to",
  "modified_at": "2016-03-13T12:52:32.123Z",
  "name": "name8",
  "number_of_games": 18,
  "official_stream_url": "official_stream_url2",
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
  "rescheduled": false,
  "results": [
    {
      "score": 64,
      "team_id": 152
    },
    {
      "score": 64,
      "team_id": 152
    },
    {
      "score": 64,
      "team_id": 152
    }
  ],
  "scheduled_at": "2016-03-13T12:52:32.123Z",
  "serie": {
    "begin_at": "2016-03-13T12:52:32.123Z",
    "description": "description2",
    "end_at": "2016-03-13T12:52:32.123Z",
    "full_name": "full_name8",
    "id": 84,
    "league_id": 36,
    "league_image_url": "league_image_url8",
    "league_name": "league_name6",
    "modified_at": "2016-03-13T12:52:32.123Z",
    "name": "name2",
    "season": "season2",
    "slug": "slug6",
    "tier": "tier4",
    "videogame": "{\"id\":23,\"name\":\"Call of Duty\",\"slug\":\"cod-mw\"}",
    "winner_id": {
      "key1": "val1",
      "key2": "val2"
    },
    "winner_type": "Player",
    "year": 2012
  },
  "serie_id": 170,
  "slug": "slug8",
  "status": "live",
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
  "tournament": {
    "begin_at": "2016-03-13T12:52:32.123Z",
    "end_at": "2016-03-13T12:52:32.123Z",
    "id": 86,
    "league_id": 38,
    "live_supported": false,
    "modified_at": "2016-03-13T12:52:32.123Z",
    "name": "name4",
    "prizepool": "prizepool6",
    "slug": "slug2",
    "winner_id": {
      "key1": "val1",
      "key2": "val2"
    },
    "winner_type": "Player"
  },
  "tournament_id": 148,
  "videogame": "{\"id\":4,\"name\":\"Dota 2\",\"slug\":\"dota-2\"}",
  "videogame_version": {
    "current": false,
    "name": "name4"
  },
  "winner": {
    "key1": "val1",
    "key2": "val2"
  },
  "winner_id": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

