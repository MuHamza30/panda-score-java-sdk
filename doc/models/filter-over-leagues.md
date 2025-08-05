
# Filter Over Leagues

## Structure

`FilterOverLeagues`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Id` | `List<Integer>` | Optional | **Constraints**: *Minimum Items*: `1`, `>= 1` | List<Integer> getId() | setId(List<Integer> id) |
| `ModifiedAt` | `List<LocalDateTime>` | Optional | **Constraints**: *Minimum Items*: `1` | List<LocalDateTime> getModifiedAt() | setModifiedAt(List<LocalDateTime> modifiedAt) |
| `Name` | `List<String>` | Optional | **Constraints**: *Minimum Items*: `1` | List<String> getName() | setName(List<String> name) |
| `Slug` | `List<String>` | Optional | **Constraints**: *Minimum Items*: `1`, *Minimum Length*: `1`, *Pattern*: `^[a-z0-9:_-]+$` | List<String> getSlug() | setSlug(List<String> slug) |
| `Url` | `List<String>` | Optional | **Constraints**: *Minimum Items*: `1` | List<String> getUrl() | setUrl(List<String> url) |

## Example (as JSON)

```json
{
  "id": [
    234,
    235
  ],
  "modified_at": [
    "2016-03-13T12:52:32.123Z"
  ],
  "name": [
    "name8"
  ],
  "slug": [
    "slug9"
  ],
  "url": [
    "url9",
    "url0"
  ]
}
```

