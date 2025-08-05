
# Range Over Matches

## Structure

`RangeOverMatches`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `BeginAt` | `List<LocalDateTime>` | Optional | **Constraints**: *Minimum Items*: `2`, *Maximum Items*: `2` | List<LocalDateTime> getBeginAt() | setBeginAt(List<LocalDateTime> beginAt) |
| `DetailedStats` | `List<Boolean>` | Optional | **Constraints**: *Minimum Items*: `2`, *Maximum Items*: `2` | List<Boolean> getDetailedStats() | setDetailedStats(List<Boolean> detailedStats) |
| `Draw` | `List<Boolean>` | Optional | **Constraints**: *Minimum Items*: `2`, *Maximum Items*: `2` | List<Boolean> getDraw() | setDraw(List<Boolean> draw) |
| `EndAt` | `List<LocalDateTime>` | Optional | **Constraints**: *Minimum Items*: `2`, *Maximum Items*: `2` | List<LocalDateTime> getEndAt() | setEndAt(List<LocalDateTime> endAt) |
| `Forfeit` | `List<Boolean>` | Optional | **Constraints**: *Minimum Items*: `2`, *Maximum Items*: `2` | List<Boolean> getForfeit() | setForfeit(List<Boolean> forfeit) |
| `Id` | `List<Integer>` | Optional | **Constraints**: *Minimum Items*: `2`, *Maximum Items*: `2`, `>= 1` | List<Integer> getId() | setId(List<Integer> id) |
| `MatchType` | [`List<MatchTypeEnum>`](../../doc/models/match-type-enum.md) | Optional | **Constraints**: *Minimum Items*: `2`, *Maximum Items*: `2` | List<MatchTypeEnum> getMatchType() | setMatchType(List<MatchTypeEnum> matchType) |
| `ModifiedAt` | `List<LocalDateTime>` | Optional | **Constraints**: *Minimum Items*: `2`, *Maximum Items*: `2` | List<LocalDateTime> getModifiedAt() | setModifiedAt(List<LocalDateTime> modifiedAt) |
| `Name` | `List<String>` | Optional | **Constraints**: *Minimum Items*: `2`, *Maximum Items*: `2` | List<String> getName() | setName(List<String> name) |
| `NumberOfGames` | `List<Integer>` | Optional | **Constraints**: *Minimum Items*: `2`, *Maximum Items*: `2`, `>= 0` | List<Integer> getNumberOfGames() | setNumberOfGames(List<Integer> numberOfGames) |
| `ScheduledAt` | `List<LocalDateTime>` | Optional | **Constraints**: *Minimum Items*: `2`, *Maximum Items*: `2` | List<LocalDateTime> getScheduledAt() | setScheduledAt(List<LocalDateTime> scheduledAt) |
| `Slug` | `List<String>` | Optional | **Constraints**: *Minimum Items*: `2`, *Maximum Items*: `2`, *Minimum Length*: `1`, *Pattern*: `^[ a-zA-Z0-9_-]+$` | List<String> getSlug() | setSlug(List<String> slug) |
| `Status` | [`List<MatchStatusEnum>`](../../doc/models/match-status-enum.md) | Optional | **Constraints**: *Minimum Items*: `2`, *Maximum Items*: `2` | List<MatchStatusEnum> getStatus() | setStatus(List<MatchStatusEnum> status) |
| `TournamentId` | `List<Integer>` | Optional | **Constraints**: *Minimum Items*: `2`, *Maximum Items*: `2`, `>= 1` | List<Integer> getTournamentId() | setTournamentId(List<Integer> tournamentId) |
| `WinnerId` | [`List<OpponentID>`](../../doc/models/containers/opponent-id.md) | Optional | **Constraints**: *Minimum Items*: `2`, *Maximum Items*: `2` | List<OpponentID> getWinnerId() | setWinnerId(List<OpponentID> winnerId) |

## Example (as JSON)

```json
{
  "begin_at": [
    "2016-03-13T12:52:32.123Z"
  ],
  "detailed_stats": [
    false
  ],
  "draw": [
    true,
    false,
    true
  ],
  "end_at": [
    "2016-03-13T12:52:32.123Z",
    "2016-03-13T12:52:32.123Z"
  ],
  "forfeit": [
    true
  ]
}
```

