
# Betting Metadata

## Structure

`BettingMetadata`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `BettingGroup` | [`BettingGroup`](../../doc/models/betting-group.md) | Required | - | BettingGroup getBettingGroup() | setBettingGroup(BettingGroup bettingGroup) |
| `Blueprint` | [`BettingGroup`](../../doc/models/betting-group.md) | Required | - | BettingGroup getBlueprint() | setBlueprint(BettingGroup blueprint) |
| `Bookable` | `boolean` | Required | Whether match can be booked | boolean getBookable() | setBookable(boolean bookable) |
| `Booked` | `boolean` | Required | Whether match has been booked | boolean getBooked() | setBooked(boolean booked) |
| `LiveAvailable` | `boolean` | Required | Whether live is available | boolean getLiveAvailable() | setLiveAvailable(boolean liveAvailable) |
| `MarketsCreated` | `boolean` | Required | Whether markets has been created | boolean getMarketsCreated() | setMarketsCreated(boolean marketsCreated) |
| `MarketsUpdatedAt` | `LocalDateTime` | Required | - | LocalDateTime getMarketsUpdatedAt() | setMarketsUpdatedAt(LocalDateTime marketsUpdatedAt) |
| `PandascoreReviewed` | `boolean` | Required | Whether PandaScore reviewed the match | boolean getPandascoreReviewed() | setPandascoreReviewed(boolean pandascoreReviewed) |
| `Settled` | `boolean` | Required | Whether match has been settled | boolean getSettled() | setSettled(boolean settled) |

## Example (as JSON)

```json
{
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
}
```

