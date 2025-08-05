
# Base Team

## Structure

`BaseTeam`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Acronym` | `String` | Required | - | String getAcronym() | setAcronym(String acronym) |
| `Id` | `int` | Required | **Constraints**: `>= 1` | int getId() | setId(int id) |
| `ImageUrl` | `String` | Required | - | String getImageUrl() | setImageUrl(String imageUrl) |
| `Location` | `String` | Required | - | String getLocation() | setLocation(String location) |
| `ModifiedAt` | `LocalDateTime` | Required | - | LocalDateTime getModifiedAt() | setModifiedAt(LocalDateTime modifiedAt) |
| `Name` | `String` | Required | - | String getName() | setName(String name) |
| `Slug` | `String` | Required | **Constraints**: *Minimum Length*: `1`, *Pattern*: `^[a-z0-9_-]+$` | String getSlug() | setSlug(String slug) |

## Example (as JSON)

```json
{
  "acronym": "acronym8",
  "id": 208,
  "image_url": "image_url2",
  "location": "location0",
  "modified_at": "2016-03-13T12:52:32.123Z",
  "name": "name6",
  "slug": "slug0"
}
```

