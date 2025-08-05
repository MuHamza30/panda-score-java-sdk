
# Range Over Players

## Structure

`RangeOverPlayers`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `BirthYear` | `List<Double>` | Optional | **Constraints**: *Minimum Items*: `2`, *Maximum Items*: `2`, `>= 0` | List<Double> getBirthYear() | setBirthYear(List<Double> birthYear) |
| `Birthday` | `List<String>` | Optional | **Constraints**: *Minimum Items*: `2`, *Maximum Items*: `2` | List<String> getBirthday() | setBirthday(List<String> birthday) |
| `FirstName` | `List<String>` | Optional | **Constraints**: *Minimum Items*: `2`, *Maximum Items*: `2` | List<String> getFirstName() | setFirstName(List<String> firstName) |
| `Hometown` | `List<String>` | Optional | **Constraints**: *Minimum Items*: `2`, *Maximum Items*: `2` | List<String> getHometown() | setHometown(List<String> hometown) |
| `Id` | `List<Integer>` | Optional | **Constraints**: *Minimum Items*: `2`, *Maximum Items*: `2`, `>= 1` | List<Integer> getId() | setId(List<Integer> id) |
| `LastName` | `List<String>` | Optional | **Constraints**: *Minimum Items*: `2`, *Maximum Items*: `2` | List<String> getLastName() | setLastName(List<String> lastName) |
| `Name` | `List<String>` | Optional | **Constraints**: *Minimum Items*: `2`, *Maximum Items*: `2` | List<String> getName() | setName(List<String> name) |
| `Nationality` | `List<String>` | Optional | **Constraints**: *Minimum Items*: `2`, *Maximum Items*: `2` | List<String> getNationality() | setNationality(List<String> nationality) |
| `Role` | `List<String>` | Optional | **Constraints**: *Minimum Items*: `2`, *Maximum Items*: `2` | List<String> getRole() | setRole(List<String> role) |
| `Slug` | `List<String>` | Optional | **Constraints**: *Minimum Items*: `2`, *Maximum Items*: `2`, *Minimum Length*: `1`, *Pattern*: `^[a-z0-9_-]+$` | List<String> getSlug() | setSlug(List<String> slug) |

## Example (as JSON)

```json
{
  "birth_year": [
    47.1,
    47.11
  ],
  "birthday": [
    "birthday5"
  ],
  "first_name": [
    "first_name0",
    "first_name1"
  ],
  "hometown": [
    "hometown6"
  ],
  "id": [
    22,
    23
  ]
}
```

