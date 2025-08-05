
# Match Live

## Structure

`MatchLive`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `OpensAt` | `LocalDateTime` | Required | - | LocalDateTime getOpensAt() | setOpensAt(LocalDateTime opensAt) |
| `Supported` | `boolean` | Required | Whether live is supported | boolean getSupported() | setSupported(boolean supported) |
| `Url` | `String` | Required | - | String getUrl() | setUrl(String url) |

## Example (as JSON)

```json
{
  "opens_at": "2016-03-13T12:52:32.123Z",
  "supported": false,
  "url": "url8"
}
```

