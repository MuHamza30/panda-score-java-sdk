
# Search Over Series

## Structure

`SearchOverSeries`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Description` | `String` | Optional | - | String getDescription() | setDescription(String description) |
| `Name` | `String` | Optional | - | String getName() | setName(String name) |
| `Season` | `String` | Optional | - | String getSeason() | setSeason(String season) |
| `Slug` | `String` | Optional | **Constraints**: *Minimum Length*: `1`, *Pattern*: `^[a-z0-9_-]+$` | String getSlug() | setSlug(String slug) |
| `Tier` | `String` | Optional | - | String getTier() | setTier(String tier) |
| `WinnerType` | [`OpponentTypeEnum`](../../doc/models/opponent-type-enum.md) | Optional | - | OpponentTypeEnum getWinnerType() | setWinnerType(OpponentTypeEnum winnerType) |

## Example (as JSON)

```json
{
  "description": "description6",
  "name": "name6",
  "season": "season6",
  "slug": "slug0",
  "tier": "tier8"
}
```

