
# Serie

A serie, an occurrence of a league event

## Structure

`Serie`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `BeginAt` | `LocalDateTime` | Required | - | LocalDateTime getBeginAt() | setBeginAt(LocalDateTime beginAt) |
| `Description` | `String` | Required | - | String getDescription() | setDescription(String description) |
| `EndAt` | `LocalDateTime` | Required | - | LocalDateTime getEndAt() | setEndAt(LocalDateTime endAt) |
| `FullName` | `String` | Required | - | String getFullName() | setFullName(String fullName) |
| `Id` | `int` | Required | **Constraints**: `>= 1` | int getId() | setId(int id) |
| `League` | [`BaseLeague`](../../doc/models/base-league.md) | Required | - | BaseLeague getLeague() | setLeague(BaseLeague league) |
| `LeagueId` | `int` | Required | **Constraints**: `>= 1` | int getLeagueId() | setLeagueId(int leagueId) |
| `ModifiedAt` | `LocalDateTime` | Required | - | LocalDateTime getModifiedAt() | setModifiedAt(LocalDateTime modifiedAt) |
| `Name` | `String` | Required | - | String getName() | setName(String name) |
| `Season` | `String` | Required | - | String getSeason() | setSeason(String season) |
| `Slug` | `String` | Required | **Constraints**: *Minimum Length*: `1`, *Pattern*: `^[a-z0-9_-]+$` | String getSlug() | setSlug(String slug) |
| `Tier` | `String` | Required | - | String getTier() | setTier(String tier) |
| `Tournaments` | [`List<BaseTournament>`](../../doc/models/base-tournament.md) | Required | - | List<BaseTournament> getTournaments() | setTournaments(List<BaseTournament> tournaments) |
| `Videogame` | [`CurrentVideogameEnum`](../../doc/models/current-videogame-enum.md) | Required | - | CurrentVideogameEnum getVideogame() | setVideogame(CurrentVideogameEnum videogame) |
| `VideogameTitle` | [`VideogameTitle`](../../doc/models/videogame-title.md) | Required | - | VideogameTitle getVideogameTitle() | setVideogameTitle(VideogameTitle videogameTitle) |
| `WinnerId` | `Object` | Required | - | Object getWinnerId() | setWinnerId(Object winnerId) |
| `WinnerType` | [`OpponentTypeEnum`](../../doc/models/opponent-type-enum.md) | Required | - | OpponentTypeEnum getWinnerType() | setWinnerType(OpponentTypeEnum winnerType) |
| `Year` | `int` | Required | **Constraints**: `>= 2012` | int getYear() | setYear(int year) |

## Example (as JSON)

```json
{
  "begin_at": "2016-03-13T12:52:32.123Z",
  "description": "description0",
  "end_at": "2016-03-13T12:52:32.123Z",
  "full_name": "full_name6",
  "id": 10,
  "league": {
    "id": 18,
    "image_url": "image_url4",
    "modified_at": "2016-03-13T12:52:32.123Z",
    "name": "name8",
    "slug": "slug2",
    "url": "url2"
  },
  "league_id": 218,
  "modified_at": "2016-03-13T12:52:32.123Z",
  "name": "name0",
  "season": "season0",
  "slug": "slug4",
  "tier": "tier2",
  "tournaments": [
    {
      "begin_at": "2016-03-13T12:52:32.123Z",
      "end_at": "2016-03-13T12:52:32.123Z",
      "id": 226,
      "league_id": 178,
      "live_supported": false,
      "modified_at": "2016-03-13T12:52:32.123Z",
      "name": "name4",
      "prizepool": "prizepool4",
      "serie_id": 2,
      "slug": "slug2",
      "winner_id": {
        "key1": "val1",
        "key2": "val2"
      },
      "winner_type": "Player"
    }
  ],
  "videogame": "{\"id\":20,\"name\":\"PUBG\",\"slug\":\"pubg\"}",
  "videogame_title": {
    "id": 106,
    "name": "name4",
    "videogame_id": 20
  },
  "winner_id": {
    "key1": "val1",
    "key2": "val2"
  },
  "winner_type": "Player",
  "year": 2012
}
```

