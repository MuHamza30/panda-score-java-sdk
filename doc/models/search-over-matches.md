
# Search Over Matches

## Structure

`SearchOverMatches`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `MatchType` | [`MatchTypeEnum`](../../doc/models/match-type-enum.md) | Optional | - | MatchTypeEnum getMatchType() | setMatchType(MatchTypeEnum matchType) |
| `Name` | `String` | Optional | - | String getName() | setName(String name) |
| `Slug` | `String` | Optional | **Constraints**: *Minimum Length*: `1`, *Pattern*: `^[ a-zA-Z0-9_-]+$` | String getSlug() | setSlug(String slug) |
| `Status` | [`MatchStatusEnum`](../../doc/models/match-status-enum.md) | Optional | - | MatchStatusEnum getStatus() | setStatus(MatchStatusEnum status) |

## Example (as JSON)

```json
{
  "match_type": "best_of",
  "name": "name0",
  "slug": "slug6",
  "status": "not_started"
}
```

