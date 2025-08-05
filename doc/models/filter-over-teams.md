
# Filter Over Teams

## Structure

`FilterOverTeams`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Acronym` | `List<String>` | Optional | **Constraints**: *Minimum Items*: `1` | List<String> getAcronym() | setAcronym(List<String> acronym) |
| `Id` | `List<Integer>` | Optional | **Constraints**: *Minimum Items*: `1`, `>= 1` | List<Integer> getId() | setId(List<Integer> id) |
| `Location` | `List<String>` | Optional | **Constraints**: *Minimum Items*: `1` | List<String> getLocation() | setLocation(List<String> location) |
| `ModifiedAt` | `List<LocalDateTime>` | Optional | **Constraints**: *Minimum Items*: `1` | List<LocalDateTime> getModifiedAt() | setModifiedAt(List<LocalDateTime> modifiedAt) |
| `Name` | `List<String>` | Optional | **Constraints**: *Minimum Items*: `1` | List<String> getName() | setName(List<String> name) |
| `Slug` | `List<String>` | Optional | **Constraints**: *Minimum Items*: `1`, *Minimum Length*: `1`, *Pattern*: `^[a-z0-9_-]+$` | List<String> getSlug() | setSlug(List<String> slug) |
| `VideogameId` | [`List<VideogameIDEnum>`](../../doc/models/videogame-id-enum.md) | Optional | **Constraints**: *Minimum Items*: `1` | List<VideogameIDEnum> getVideogameId() | setVideogameId(List<VideogameIDEnum> videogameId) |

## Example (as JSON)

```json
{
  "acronym": [
    "acronym4"
  ],
  "id": [
    138
  ],
  "location": [
    "location7"
  ],
  "modified_at": [
    "2016-03-13T12:52:32.123Z",
    "2016-03-13T12:52:32.123Z",
    "2016-03-13T12:52:32.123Z"
  ],
  "name": [
    "name6",
    "name7",
    "name8"
  ]
}
```

