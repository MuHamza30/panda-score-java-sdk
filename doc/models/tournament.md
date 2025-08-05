
# Tournament

## Structure

`Tournament`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `BeginAt` | `LocalDateTime` | Required | - | LocalDateTime getBeginAt() | setBeginAt(LocalDateTime beginAt) |
| `EndAt` | `LocalDateTime` | Required | - | LocalDateTime getEndAt() | setEndAt(LocalDateTime endAt) |
| `ExpectedRoster` | [`List<TournamentRosterItem>`](../../doc/models/tournament-roster-item.md) | Required | - | List<TournamentRosterItem> getExpectedRoster() | setExpectedRoster(List<TournamentRosterItem> expectedRoster) |
| `Id` | `int` | Required | **Constraints**: `>= 1` | int getId() | setId(int id) |
| `League` | [`BaseLeague`](../../doc/models/base-league.md) | Required | - | BaseLeague getLeague() | setLeague(BaseLeague league) |
| `LeagueId` | `int` | Required | **Constraints**: `>= 1` | int getLeagueId() | setLeagueId(int leagueId) |
| `LiveSupported` | `boolean` | Required | Whether live is supported | boolean getLiveSupported() | setLiveSupported(boolean liveSupported) |
| `Matches` | [`List<BaseMatch>`](../../doc/models/base-match.md) | Required | - | List<BaseMatch> getMatches() | setMatches(List<BaseMatch> matches) |
| `ModifiedAt` | `LocalDateTime` | Required | - | LocalDateTime getModifiedAt() | setModifiedAt(LocalDateTime modifiedAt) |
| `Name` | `String` | Required | - | String getName() | setName(String name) |
| `Prizepool` | `String` | Required | - | String getPrizepool() | setPrizepool(String prizepool) |
| `Serie` | [`BaseSerie`](../../doc/models/base-serie.md) | Required | - | BaseSerie getSerie() | setSerie(BaseSerie serie) |
| `SerieId` | `int` | Required | **Constraints**: `>= 1` | int getSerieId() | setSerieId(int serieId) |
| `Slug` | `String` | Required | **Constraints**: *Minimum Length*: `1`, *Pattern*: `^[a-z0-9_-]+$` | String getSlug() | setSlug(String slug) |
| `Teams` | [`List<BaseTeam>`](../../doc/models/base-team.md) | Required | - | List<BaseTeam> getTeams() | setTeams(List<BaseTeam> teams) |
| `Videogame` | [`CurrentVideogameEnum`](../../doc/models/current-videogame-enum.md) | Required | - | CurrentVideogameEnum getVideogame() | setVideogame(CurrentVideogameEnum videogame) |
| `WinnerId` | `Object` | Required | - | Object getWinnerId() | setWinnerId(Object winnerId) |
| `WinnerType` | [`OpponentTypeEnum`](../../doc/models/opponent-type-enum.md) | Required | - | OpponentTypeEnum getWinnerType() | setWinnerType(OpponentTypeEnum winnerType) |

## Example (as JSON)

```json
{
  "begin_at": "2016-03-13T12:52:32.123Z",
  "end_at": "2016-03-13T12:52:32.123Z",
  "expected_roster": [
    {
      "players": [
        {
          "birth_year": 194.36,
          "birthday": "birthday4",
          "first_name": "first_name4",
          "hometown": "hometown8",
          "id": 44,
          "image_url": "image_url0",
          "last_name": "last_name2",
          "name": "name4",
          "nationality": "nationality2",
          "role": "role2",
          "slug": "slug8"
        }
      ],
      "team": {
        "acronym": "acronym2",
        "id": 128,
        "image_url": "image_url6",
        "location": "location4",
        "modified_at": "2016-03-13T12:52:32.123Z",
        "name": "name0",
        "slug": "slug4"
      }
    }
  ],
  "id": 14,
  "league": {
    "id": 18,
    "image_url": "image_url4",
    "modified_at": "2016-03-13T12:52:32.123Z",
    "name": "name8",
    "slug": "slug2",
    "url": "url2"
  },
  "league_id": 222,
  "live_supported": false,
  "matches": [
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
      "id": 168,
      "live": {
        "opens_at": "2016-03-13T12:52:32.123Z",
        "supported": false,
        "url": "url2"
      },
      "live_embed_url": "live_embed_url0",
      "match_type": "best_of",
      "modified_at": "2016-03-13T12:52:32.123Z",
      "name": "name2",
      "number_of_games": 128,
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
      "tournament_id": 2,
      "winner_id": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "modified_at": "2016-03-13T12:52:32.123Z",
  "name": "name2",
  "prizepool": "prizepool2",
  "serie": {
    "begin_at": "2016-03-13T12:52:32.123Z",
    "description": "description2",
    "end_at": "2016-03-13T12:52:32.123Z",
    "full_name": "full_name8",
    "id": 84,
    "league_id": 36,
    "modified_at": "2016-03-13T12:52:32.123Z",
    "name": "name2",
    "season": "season2",
    "slug": "slug6",
    "tier": "tier4",
    "winner_id": {
      "key1": "val1",
      "key2": "val2"
    },
    "winner_type": "Player",
    "year": 2012
  },
  "serie_id": 214,
  "slug": "slug6",
  "teams": [
    {
      "acronym": "acronym0",
      "id": 82,
      "image_url": "image_url4",
      "location": "location2",
      "modified_at": "2016-03-13T12:52:32.123Z",
      "name": "name8",
      "slug": "slug8"
    }
  ],
  "videogame": "{\"id\":23,\"name\":\"Call of Duty\",\"slug\":\"cod-mw\"}",
  "winner_id": {
    "key1": "val1",
    "key2": "val2"
  },
  "winner_type": "Player"
}
```

