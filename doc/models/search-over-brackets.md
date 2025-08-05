
# Search Over Brackets

## Structure

`SearchOverBrackets`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `LiveEmbedUrl` | `String` | Optional | Use `.streams.official.embed_url` instead | String getLiveEmbedUrl() | setLiveEmbedUrl(String liveEmbedUrl) |
| `MatchType` | [`MatchTypeEnum`](../../doc/models/match-type-enum.md) | Optional | - | MatchTypeEnum getMatchType() | setMatchType(MatchTypeEnum matchType) |
| `Name` | `String` | Optional | - | String getName() | setName(String name) |
| `OfficialStreamUrl` | `String` | Optional | Use `.streams.official.raw_url` instead | String getOfficialStreamUrl() | setOfficialStreamUrl(String officialStreamUrl) |
| `Slug` | `String` | Optional | **Constraints**: *Minimum Length*: `1`, *Pattern*: `^[ a-zA-Z0-9_-]+$` | String getSlug() | setSlug(String slug) |
| `Status` | [`MatchStatusEnum`](../../doc/models/match-status-enum.md) | Optional | - | MatchStatusEnum getStatus() | setStatus(MatchStatusEnum status) |

## Example (as JSON)

```json
{
  "live_embed_url": "live_embed_url4",
  "match_type": "best_of",
  "name": "name6",
  "official_stream_url": "official_stream_url0",
  "slug": "slug0"
}
```

