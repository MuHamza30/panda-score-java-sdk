
# Base League

## Structure

`BaseLeague`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Id` | `int` | Required | **Constraints**: `>= 1` | int getId() | setId(int id) |
| `ImageUrl` | `String` | Required | - | String getImageUrl() | setImageUrl(String imageUrl) |
| `ModifiedAt` | `LocalDateTime` | Required | - | LocalDateTime getModifiedAt() | setModifiedAt(LocalDateTime modifiedAt) |
| `Name` | `String` | Required | - | String getName() | setName(String name) |
| `Slug` | `String` | Required | **Constraints**: *Minimum Length*: `1`, *Pattern*: `^[a-z0-9:_-]+$` | String getSlug() | setSlug(String slug) |
| `Url` | `String` | Required | - | String getUrl() | setUrl(String url) |

## Example (as JSON)

```json
{
  "id": 186,
  "image_url": "image_url8",
  "modified_at": "2016-03-13T12:52:32.123Z",
  "name": "name2",
  "slug": "slug6",
  "url": "url6"
}
```

