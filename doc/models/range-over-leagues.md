
# Range Over Leagues

## Structure

`RangeOverLeagues`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Id` | `List<Integer>` | Optional | **Constraints**: *Minimum Items*: `2`, *Maximum Items*: `2`, `>= 1` | List<Integer> getId() | setId(List<Integer> id) |
| `ModifiedAt` | `List<LocalDateTime>` | Optional | **Constraints**: *Minimum Items*: `2`, *Maximum Items*: `2` | List<LocalDateTime> getModifiedAt() | setModifiedAt(List<LocalDateTime> modifiedAt) |
| `Name` | `List<String>` | Optional | **Constraints**: *Minimum Items*: `2`, *Maximum Items*: `2` | List<String> getName() | setName(List<String> name) |
| `Slug` | `List<String>` | Optional | **Constraints**: *Minimum Items*: `2`, *Maximum Items*: `2`, *Minimum Length*: `1`, *Pattern*: `^[a-z0-9:_-]+$` | List<String> getSlug() | setSlug(List<String> slug) |
| `Url` | `List<String>` | Optional | **Constraints**: *Minimum Items*: `2`, *Maximum Items*: `2` | List<String> getUrl() | setUrl(List<String> url) |

## Example (as JSON)

```json
{
  "id": [
    82
  ],
  "modified_at": [
    "2016-03-13T12:52:32.123Z",
    "2016-03-13T12:52:32.123Z",
    "2016-03-13T12:52:32.123Z"
  ],
  "name": [
    "name8",
    "name9",
    "name0"
  ],
  "slug": [
    "slug1",
    "slug0",
    "slug9"
  ],
  "url": [
    "url9"
  ]
}
```

