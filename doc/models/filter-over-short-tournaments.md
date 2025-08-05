
# Filter Over Short Tournaments

## Structure

`FilterOverShortTournaments`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `BeginAt` | `List<LocalDateTime>` | Optional | **Constraints**: *Minimum Items*: `1` | List<LocalDateTime> getBeginAt() | setBeginAt(List<LocalDateTime> beginAt) |
| `EndAt` | `List<LocalDateTime>` | Optional | **Constraints**: *Minimum Items*: `1` | List<LocalDateTime> getEndAt() | setEndAt(List<LocalDateTime> endAt) |
| `Id` | `List<Integer>` | Optional | **Constraints**: *Minimum Items*: `1`, `>= 1` | List<Integer> getId() | setId(List<Integer> id) |
| `LiveSupported` | `Boolean` | Optional | Whether live is supported | Boolean getLiveSupported() | setLiveSupported(Boolean liveSupported) |
| `ModifiedAt` | `List<LocalDateTime>` | Optional | **Constraints**: *Minimum Items*: `1` | List<LocalDateTime> getModifiedAt() | setModifiedAt(List<LocalDateTime> modifiedAt) |
| `Name` | `List<String>` | Optional | **Constraints**: *Minimum Items*: `1` | List<String> getName() | setName(List<String> name) |
| `Prizepool` | `List<String>` | Optional | **Constraints**: *Minimum Items*: `1` | List<String> getPrizepool() | setPrizepool(List<String> prizepool) |
| `SerieId` | `List<Integer>` | Optional | **Constraints**: *Minimum Items*: `1`, `>= 1` | List<Integer> getSerieId() | setSerieId(List<Integer> serieId) |
| `Slug` | `List<String>` | Optional | **Constraints**: *Minimum Items*: `1`, *Minimum Length*: `1`, *Pattern*: `^[a-z0-9_-]+$` | List<String> getSlug() | setSlug(List<String> slug) |
| `WinnerId` | [`List<OpponentID>`](../../doc/models/containers/opponent-id.md) | Optional | **Constraints**: *Minimum Items*: `1` | List<OpponentID> getWinnerId() | setWinnerId(List<OpponentID> winnerId) |
| `WinnerType` | [`List<OpponentTypeEnum>`](../../doc/models/opponent-type-enum.md) | Optional | **Constraints**: *Minimum Items*: `1` | List<OpponentTypeEnum> getWinnerType() | setWinnerType(List<OpponentTypeEnum> winnerType) |

## Example (as JSON)

```json
{
  "begin_at": [
    "2016-03-13T12:52:32.123Z",
    "2016-03-13T12:52:32.123Z",
    "2016-03-13T12:52:32.123Z"
  ],
  "end_at": [
    "2016-03-13T12:52:32.123Z"
  ],
  "id": [
    78,
    79,
    80
  ],
  "live_supported": false,
  "modified_at": [
    "2016-03-13T12:52:32.123Z",
    "2016-03-13T12:52:32.123Z"
  ]
}
```

