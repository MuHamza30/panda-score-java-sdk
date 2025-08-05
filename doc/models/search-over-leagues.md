
# Search Over Leagues

## Structure

`SearchOverLeagues`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Name` | `String` | Optional | - | String getName() | setName(String name) |
| `Slug` | `String` | Optional | **Constraints**: *Minimum Length*: `1`, *Pattern*: `^[a-z0-9:_-]+$` | String getSlug() | setSlug(String slug) |
| `Url` | `String` | Optional | - | String getUrl() | setUrl(String url) |

## Example (as JSON)

```json
{
  "name": "name0",
  "slug": "slug6",
  "url": "url4"
}
```

