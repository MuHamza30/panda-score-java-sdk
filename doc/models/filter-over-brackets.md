
# Filter Over Brackets

## Structure

`FilterOverBrackets`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `BeginAt` | `List<LocalDateTime>` | Optional | **Constraints**: *Minimum Items*: `1` | List<LocalDateTime> getBeginAt() | setBeginAt(List<LocalDateTime> beginAt) |
| `DetailedStats` | `Boolean` | Optional | Whether the match offers full stats | Boolean getDetailedStats() | setDetailedStats(Boolean detailedStats) |
| `Draw` | `Boolean` | Optional | Whether result of the match is a draw | Boolean getDraw() | setDraw(Boolean draw) |
| `EndAt` | `List<LocalDateTime>` | Optional | **Constraints**: *Minimum Items*: `1` | List<LocalDateTime> getEndAt() | setEndAt(List<LocalDateTime> endAt) |
| `Forfeit` | `Boolean` | Optional | Whether match was forfeited | Boolean getForfeit() | setForfeit(Boolean forfeit) |
| `GameAdvantage` | [`List<OpponentID>`](../../doc/models/containers/opponent-id.md) | Optional | **Constraints**: *Minimum Items*: `1` | List<OpponentID> getGameAdvantage() | setGameAdvantage(List<OpponentID> gameAdvantage) |
| `Id` | `List<Integer>` | Optional | **Constraints**: *Minimum Items*: `1`, `>= 1` | List<Integer> getId() | setId(List<Integer> id) |
| `LiveEmbedUrl` | `List<String>` | Optional | **Constraints**: *Minimum Items*: `1` | List<String> getLiveEmbedUrl() | setLiveEmbedUrl(List<String> liveEmbedUrl) |
| `MatchType` | [`List<MatchTypeEnum>`](../../doc/models/match-type-enum.md) | Optional | **Constraints**: *Minimum Items*: `1` | List<MatchTypeEnum> getMatchType() | setMatchType(List<MatchTypeEnum> matchType) |
| `ModifiedAt` | `List<LocalDateTime>` | Optional | **Constraints**: *Minimum Items*: `1` | List<LocalDateTime> getModifiedAt() | setModifiedAt(List<LocalDateTime> modifiedAt) |
| `Name` | `List<String>` | Optional | **Constraints**: *Minimum Items*: `1` | List<String> getName() | setName(List<String> name) |
| `NumberOfGames` | `List<Integer>` | Optional | **Constraints**: *Minimum Items*: `1`, `>= 0` | List<Integer> getNumberOfGames() | setNumberOfGames(List<Integer> numberOfGames) |
| `OfficialStreamUrl` | `List<String>` | Optional | **Constraints**: *Minimum Items*: `1` | List<String> getOfficialStreamUrl() | setOfficialStreamUrl(List<String> officialStreamUrl) |
| `OriginalScheduledAt` | `List<LocalDateTime>` | Optional | **Constraints**: *Minimum Items*: `1` | List<LocalDateTime> getOriginalScheduledAt() | setOriginalScheduledAt(List<LocalDateTime> originalScheduledAt) |
| `ScheduledAt` | `List<LocalDateTime>` | Optional | **Constraints**: *Minimum Items*: `1` | List<LocalDateTime> getScheduledAt() | setScheduledAt(List<LocalDateTime> scheduledAt) |
| `Slug` | `List<String>` | Optional | **Constraints**: *Minimum Items*: `1`, *Minimum Length*: `1`, *Pattern*: `^[ a-zA-Z0-9_-]+$` | List<String> getSlug() | setSlug(List<String> slug) |
| `Status` | [`List<MatchStatusEnum>`](../../doc/models/match-status-enum.md) | Optional | **Constraints**: *Minimum Items*: `1` | List<MatchStatusEnum> getStatus() | setStatus(List<MatchStatusEnum> status) |
| `TournamentId` | `List<Integer>` | Optional | **Constraints**: *Minimum Items*: `1`, `>= 1` | List<Integer> getTournamentId() | setTournamentId(List<Integer> tournamentId) |
| `WinnerId` | [`List<OpponentID>`](../../doc/models/containers/opponent-id.md) | Optional | **Constraints**: *Minimum Items*: `1` | List<OpponentID> getWinnerId() | setWinnerId(List<OpponentID> winnerId) |

## Example (as JSON)

```json
{
  "begin_at": [
    "2016-03-13T12:52:32.123Z"
  ],
  "detailed_stats": false,
  "draw": false,
  "end_at": [
    "2016-03-13T12:52:32.123Z",
    "2016-03-13T12:52:32.123Z"
  ],
  "forfeit": false
}
```

