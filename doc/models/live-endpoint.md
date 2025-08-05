
# Live Endpoint

## Structure

`LiveEndpoint`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `BeginAt` | `LocalDateTime` | Required | - | LocalDateTime getBeginAt() | setBeginAt(LocalDateTime beginAt) |
| `ExpectedBeginAt` | `LocalDateTime` | Required | - | LocalDateTime getExpectedBeginAt() | setExpectedBeginAt(LocalDateTime expectedBeginAt) |
| `LastActive` | `Integer` | Required | **Constraints**: `>= 0` | Integer getLastActive() | setLastActive(Integer lastActive) |
| `MatchId` | `int` | Required | **Constraints**: `>= 1` | int getMatchId() | setMatchId(int matchId) |
| `Open` | `boolean` | Required | Whether live is open | boolean getOpen() | setOpen(boolean open) |
| `Type` | [`LiveTypeEnum`](../../doc/models/live-type-enum.md) | Required | - | LiveTypeEnum getType() | setType(LiveTypeEnum type) |
| `Url` | `String` | Required | - | String getUrl() | setUrl(String url) |

## Example (as JSON)

```json
{
  "begin_at": "2016-03-13T12:52:32.123Z",
  "expected_begin_at": "2016-03-13T12:52:32.123Z",
  "last_active": 72,
  "match_id": 208,
  "open": false,
  "type": "events",
  "url": "url2"
}
```

