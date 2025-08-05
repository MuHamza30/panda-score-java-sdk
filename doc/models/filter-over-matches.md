
# Filter Over Matches

## Structure

`FilterOverMatches`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `BeginAt` | `List<LocalDateTime>` | Optional | **Constraints**: *Minimum Items*: `1` | List<LocalDateTime> getBeginAt() | setBeginAt(List<LocalDateTime> beginAt) |
| `DetailedStats` | `Boolean` | Optional | Whether the match offers full stats | Boolean getDetailedStats() | setDetailedStats(Boolean detailedStats) |
| `Draw` | `Boolean` | Optional | Whether result of the match is a draw | Boolean getDraw() | setDraw(Boolean draw) |
| `EndAt` | `List<LocalDateTime>` | Optional | **Constraints**: *Minimum Items*: `1` | List<LocalDateTime> getEndAt() | setEndAt(List<LocalDateTime> endAt) |
| `Finished` | `Boolean` | Optional | - | Boolean getFinished() | setFinished(Boolean finished) |
| `Forfeit` | `Boolean` | Optional | Whether match was forfeited | Boolean getForfeit() | setForfeit(Boolean forfeit) |
| `Future` | `Boolean` | Optional | - | Boolean getFuture() | setFuture(Boolean future) |
| `Id` | `List<Integer>` | Optional | **Constraints**: *Minimum Items*: `1`, `>= 1` | List<Integer> getId() | setId(List<Integer> id) |
| `LeagueId` | `List<Integer>` | Optional | **Constraints**: *Minimum Items*: `1`, `>= 1` | List<Integer> getLeagueId() | setLeagueId(List<Integer> leagueId) |
| `MatchType` | [`List<MatchTypeEnum>`](../../doc/models/match-type-enum.md) | Optional | **Constraints**: *Minimum Items*: `1` | List<MatchTypeEnum> getMatchType() | setMatchType(List<MatchTypeEnum> matchType) |
| `ModifiedAt` | `List<LocalDateTime>` | Optional | **Constraints**: *Minimum Items*: `1` | List<LocalDateTime> getModifiedAt() | setModifiedAt(List<LocalDateTime> modifiedAt) |
| `Name` | `List<String>` | Optional | **Constraints**: *Minimum Items*: `1` | List<String> getName() | setName(List<String> name) |
| `NotStarted` | `Boolean` | Optional | - | Boolean getNotStarted() | setNotStarted(Boolean notStarted) |
| `NumberOfGames` | `List<Integer>` | Optional | **Constraints**: *Minimum Items*: `1`, `>= 0` | List<Integer> getNumberOfGames() | setNumberOfGames(List<Integer> numberOfGames) |
| `OpponentId` | [`List<TeamIDOrSlug>`](../../doc/models/containers/team-id-or-slug.md) | Optional | A team ID or slug<br><br>**Constraints**: *Minimum Items*: `1` | List<TeamIDOrSlug> getOpponentId() | setOpponentId(List<TeamIDOrSlug> opponentId) |
| `Past` | `Boolean` | Optional | - | Boolean getPast() | setPast(Boolean past) |
| `Running` | `Boolean` | Optional | - | Boolean getRunning() | setRunning(Boolean running) |
| `ScheduledAt` | `List<LocalDateTime>` | Optional | **Constraints**: *Minimum Items*: `1` | List<LocalDateTime> getScheduledAt() | setScheduledAt(List<LocalDateTime> scheduledAt) |
| `SerieId` | `List<Integer>` | Optional | **Constraints**: *Minimum Items*: `1`, `>= 1` | List<Integer> getSerieId() | setSerieId(List<Integer> serieId) |
| `Slug` | `List<String>` | Optional | **Constraints**: *Minimum Items*: `1`, *Minimum Length*: `1`, *Pattern*: `^[ a-zA-Z0-9_-]+$` | List<String> getSlug() | setSlug(List<String> slug) |
| `Status` | [`List<MatchStatusEnum>`](../../doc/models/match-status-enum.md) | Optional | **Constraints**: *Minimum Items*: `1` | List<MatchStatusEnum> getStatus() | setStatus(List<MatchStatusEnum> status) |
| `TournamentId` | `List<Integer>` | Optional | **Constraints**: *Minimum Items*: `1`, `>= 1` | List<Integer> getTournamentId() | setTournamentId(List<Integer> tournamentId) |
| `Unscheduled` | `Boolean` | Optional | - | Boolean getUnscheduled() | setUnscheduled(Boolean unscheduled) |
| `Videogame` | [`List<VideogameIDOrSlug>`](../../doc/models/containers/videogame-id-or-slug.md) | Optional | A videogame ID or slug<br><br>**Constraints**: *Minimum Items*: `1` | List<VideogameIDOrSlug> getVideogame() | setVideogame(List<VideogameIDOrSlug> videogame) |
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
  "finished": false
}
```

