
# Filter Over Players

## Structure

`FilterOverPlayers`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `BirthYear` | `List<Double>` | Optional | **Constraints**: *Minimum Items*: `1`, `>= 0` | List<Double> getBirthYear() | setBirthYear(List<Double> birthYear) |
| `Birthday` | `List<String>` | Optional | **Constraints**: *Minimum Items*: `1` | List<String> getBirthday() | setBirthday(List<String> birthday) |
| `FirstName` | `List<String>` | Optional | **Constraints**: *Minimum Items*: `1` | List<String> getFirstName() | setFirstName(List<String> firstName) |
| `Hometown` | `List<String>` | Optional | **Constraints**: *Minimum Items*: `1` | List<String> getHometown() | setHometown(List<String> hometown) |
| `Id` | `List<Integer>` | Optional | **Constraints**: *Minimum Items*: `1`, `>= 1` | List<Integer> getId() | setId(List<Integer> id) |
| `LastName` | `List<String>` | Optional | **Constraints**: *Minimum Items*: `1` | List<String> getLastName() | setLastName(List<String> lastName) |
| `Name` | `List<String>` | Optional | **Constraints**: *Minimum Items*: `1` | List<String> getName() | setName(List<String> name) |
| `Nationality` | `List<String>` | Optional | **Constraints**: *Minimum Items*: `1` | List<String> getNationality() | setNationality(List<String> nationality) |
| `Role` | `List<String>` | Optional | **Constraints**: *Minimum Items*: `1` | List<String> getRole() | setRole(List<String> role) |
| `Slug` | `List<String>` | Optional | **Constraints**: *Minimum Items*: `1`, *Minimum Length*: `1`, *Pattern*: `^[a-z0-9_-]+$` | List<String> getSlug() | setSlug(List<String> slug) |
| `TeamId` | `List<Integer>` | Optional | **Constraints**: *Minimum Items*: `1`, `>= 1` | List<Integer> getTeamId() | setTeamId(List<Integer> teamId) |
| `VideogameId` | [`List<VideogameIDEnum>`](../../doc/models/videogame-id-enum.md) | Optional | **Constraints**: *Minimum Items*: `1` | List<VideogameIDEnum> getVideogameId() | setVideogameId(List<VideogameIDEnum> videogameId) |

## Example (as JSON)

```json
{
  "birth_year": [
    179.16,
    179.17
  ],
  "birthday": [
    "birthday9"
  ],
  "first_name": [
    "first_name4",
    "first_name5"
  ],
  "hometown": [
    "hometown0"
  ],
  "id": [
    128,
    129
  ]
}
```

