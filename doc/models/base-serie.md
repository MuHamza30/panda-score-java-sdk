
# Base Serie

## Structure

`BaseSerie`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `BeginAt` | `LocalDateTime` | Required | - | LocalDateTime getBeginAt() | setBeginAt(LocalDateTime beginAt) |
| `Description` | `String` | Required | - | String getDescription() | setDescription(String description) |
| `EndAt` | `LocalDateTime` | Required | - | LocalDateTime getEndAt() | setEndAt(LocalDateTime endAt) |
| `FullName` | `String` | Required | - | String getFullName() | setFullName(String fullName) |
| `Id` | `int` | Required | **Constraints**: `>= 1` | int getId() | setId(int id) |
| `LeagueId` | `int` | Required | **Constraints**: `>= 1` | int getLeagueId() | setLeagueId(int leagueId) |
| `ModifiedAt` | `LocalDateTime` | Required | - | LocalDateTime getModifiedAt() | setModifiedAt(LocalDateTime modifiedAt) |
| `Name` | `String` | Required | - | String getName() | setName(String name) |
| `Season` | `String` | Required | - | String getSeason() | setSeason(String season) |
| `Slug` | `String` | Required | **Constraints**: *Minimum Length*: `1`, *Pattern*: `^[a-z0-9_-]+$` | String getSlug() | setSlug(String slug) |
| `Tier` | `String` | Required | - | String getTier() | setTier(String tier) |
| `WinnerId` | `Object` | Required | - | Object getWinnerId() | setWinnerId(Object winnerId) |
| `WinnerType` | [`OpponentTypeEnum`](../../doc/models/opponent-type-enum.md) | Required | - | OpponentTypeEnum getWinnerType() | setWinnerType(OpponentTypeEnum winnerType) |
| `Year` | `int` | Required | **Constraints**: `>= 2012` | int getYear() | setYear(int year) |

## Example (as JSON)

```json
{
  "begin_at": "2016-03-13T12:52:32.123Z",
  "description": "description2",
  "end_at": "2016-03-13T12:52:32.123Z",
  "full_name": "full_name4",
  "id": 176,
  "league_id": 128,
  "modified_at": "2016-03-13T12:52:32.123Z",
  "name": "name8",
  "season": "season8",
  "slug": "slug8",
  "tier": "tier0",
  "winner_id": {
    "key1": "val1",
    "key2": "val2"
  },
  "winner_type": "Player",
  "year": 2012
}
```

