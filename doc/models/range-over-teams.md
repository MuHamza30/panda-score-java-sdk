
# Range Over Teams

## Structure

`RangeOverTeams`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Acronym` | `List<String>` | Optional | **Constraints**: *Minimum Items*: `2`, *Maximum Items*: `2` | List<String> getAcronym() | setAcronym(List<String> acronym) |
| `Id` | `List<Integer>` | Optional | **Constraints**: *Minimum Items*: `2`, *Maximum Items*: `2`, `>= 1` | List<Integer> getId() | setId(List<Integer> id) |
| `Location` | `List<String>` | Optional | **Constraints**: *Minimum Items*: `2`, *Maximum Items*: `2` | List<String> getLocation() | setLocation(List<String> location) |
| `ModifiedAt` | `List<LocalDateTime>` | Optional | **Constraints**: *Minimum Items*: `2`, *Maximum Items*: `2` | List<LocalDateTime> getModifiedAt() | setModifiedAt(List<LocalDateTime> modifiedAt) |
| `Name` | `List<String>` | Optional | **Constraints**: *Minimum Items*: `2`, *Maximum Items*: `2` | List<String> getName() | setName(List<String> name) |
| `Slug` | `List<String>` | Optional | **Constraints**: *Minimum Items*: `2`, *Maximum Items*: `2`, *Minimum Length*: `1`, *Pattern*: `^[a-z0-9_-]+$` | List<String> getSlug() | setSlug(List<String> slug) |

## Example (as JSON)

```json
{
  "acronym": [
    "acronym0",
    "acronym1",
    "acronym2"
  ],
  "id": [
    96,
    97,
    98
  ],
  "location": [
    "location3",
    "location4",
    "location5"
  ],
  "modified_at": [
    "2016-03-13T12:52:32.123Z",
    "2016-03-13T12:52:32.123Z"
  ],
  "name": [
    "name2",
    "name3"
  ]
}
```

