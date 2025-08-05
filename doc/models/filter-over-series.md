
# Filter Over Series

## Structure

`FilterOverSeries`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `BeginAt` | `List<LocalDateTime>` | Optional | **Constraints**: *Minimum Items*: `1` | List<LocalDateTime> getBeginAt() | setBeginAt(List<LocalDateTime> beginAt) |
| `Description` | `List<String>` | Optional | **Constraints**: *Minimum Items*: `1` | List<String> getDescription() | setDescription(List<String> description) |
| `EndAt` | `List<LocalDateTime>` | Optional | **Constraints**: *Minimum Items*: `1` | List<LocalDateTime> getEndAt() | setEndAt(List<LocalDateTime> endAt) |
| `Id` | `List<Integer>` | Optional | **Constraints**: *Minimum Items*: `1`, `>= 1` | List<Integer> getId() | setId(List<Integer> id) |
| `LeagueId` | `List<Integer>` | Optional | **Constraints**: *Minimum Items*: `1`, `>= 1` | List<Integer> getLeagueId() | setLeagueId(List<Integer> leagueId) |
| `ModifiedAt` | `List<LocalDateTime>` | Optional | **Constraints**: *Minimum Items*: `1` | List<LocalDateTime> getModifiedAt() | setModifiedAt(List<LocalDateTime> modifiedAt) |
| `Name` | `List<String>` | Optional | **Constraints**: *Minimum Items*: `1` | List<String> getName() | setName(List<String> name) |
| `Season` | `List<String>` | Optional | **Constraints**: *Minimum Items*: `1` | List<String> getSeason() | setSeason(List<String> season) |
| `Slug` | `List<String>` | Optional | **Constraints**: *Minimum Items*: `1`, *Minimum Length*: `1`, *Pattern*: `^[a-z0-9_-]+$` | List<String> getSlug() | setSlug(List<String> slug) |
| `Tier` | `List<String>` | Optional | **Constraints**: *Minimum Items*: `1` | List<String> getTier() | setTier(List<String> tier) |
| `WinnerId` | [`List<OpponentID>`](../../doc/models/containers/opponent-id.md) | Optional | **Constraints**: *Minimum Items*: `1` | List<OpponentID> getWinnerId() | setWinnerId(List<OpponentID> winnerId) |
| `WinnerType` | [`List<OpponentTypeEnum>`](../../doc/models/opponent-type-enum.md) | Optional | **Constraints**: *Minimum Items*: `1` | List<OpponentTypeEnum> getWinnerType() | setWinnerType(List<OpponentTypeEnum> winnerType) |
| `Year` | `List<Integer>` | Optional | **Constraints**: *Minimum Items*: `1`, `>= 2012` | List<Integer> getYear() | setYear(List<Integer> year) |

## Example (as JSON)

```json
{
  "begin_at": [
    "2016-03-13T12:52:32.123Z",
    "2016-03-13T12:52:32.123Z"
  ],
  "description": [
    "description5",
    "description4",
    "description3"
  ],
  "end_at": [
    "2016-03-13T12:52:32.123Z",
    "2016-03-13T12:52:32.123Z",
    "2016-03-13T12:52:32.123Z"
  ],
  "id": [
    134
  ],
  "league_id": [
    62
  ]
}
```

