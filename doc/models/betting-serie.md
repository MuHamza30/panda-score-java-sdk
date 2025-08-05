
# Betting Serie

## Structure

`BettingSerie`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `BeginAt` | `LocalDateTime` | Required | - | LocalDateTime getBeginAt() | setBeginAt(LocalDateTime beginAt) |
| `Description` | `String` | Required | - | String getDescription() | setDescription(String description) |
| `EndAt` | `LocalDateTime` | Required | - | LocalDateTime getEndAt() | setEndAt(LocalDateTime endAt) |
| `FullName` | `String` | Required | - | String getFullName() | setFullName(String fullName) |
| `Id` | `int` | Required | **Constraints**: `>= 1` | int getId() | setId(int id) |
| `LeagueId` | `int` | Required | **Constraints**: `>= 1` | int getLeagueId() | setLeagueId(int leagueId) |
| `LeagueImageUrl` | `String` | Required | - | String getLeagueImageUrl() | setLeagueImageUrl(String leagueImageUrl) |
| `LeagueName` | `String` | Required | - | String getLeagueName() | setLeagueName(String leagueName) |
| `ModifiedAt` | `LocalDateTime` | Required | - | LocalDateTime getModifiedAt() | setModifiedAt(LocalDateTime modifiedAt) |
| `Name` | `String` | Required | - | String getName() | setName(String name) |
| `Season` | `String` | Required | - | String getSeason() | setSeason(String season) |
| `Slug` | `String` | Required | **Constraints**: *Minimum Length*: `1`, *Pattern*: `^[a-z0-9_-]+$` | String getSlug() | setSlug(String slug) |
| `Tier` | `String` | Required | - | String getTier() | setTier(String tier) |
| `Videogame` | [`CurrentVideogameEnum`](../../doc/models/current-videogame-enum.md) | Required | - | CurrentVideogameEnum getVideogame() | setVideogame(CurrentVideogameEnum videogame) |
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
  "id": 66,
  "league_id": 18,
  "league_image_url": "league_image_url6",
  "league_name": "league_name4",
  "modified_at": "2016-03-13T12:52:32.123Z",
  "name": "name0",
  "season": "season0",
  "slug": "slug6",
  "tier": "tier2",
  "videogame": "{\"id\":20,\"name\":\"PUBG\",\"slug\":\"pubg\"}",
  "winner_id": {
    "key1": "val1",
    "key2": "val2"
  },
  "winner_type": "Player",
  "year": 2012
}
```

