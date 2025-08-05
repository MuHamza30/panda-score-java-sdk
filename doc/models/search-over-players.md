
# Search Over Players

## Structure

`SearchOverPlayers`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Birthday` | `String` | Optional | Not present if the client did not subscribe to the appropriate plan. | String getBirthday() | setBirthday(String birthday) |
| `FirstName` | `String` | Optional | - | String getFirstName() | setFirstName(String firstName) |
| `Hometown` | `String` | Optional | - | String getHometown() | setHometown(String hometown) |
| `LastName` | `String` | Optional | - | String getLastName() | setLastName(String lastName) |
| `Name` | `String` | Optional | - | String getName() | setName(String name) |
| `Nationality` | `String` | Optional | - | String getNationality() | setNationality(String nationality) |
| `Role` | `String` | Optional | - | String getRole() | setRole(String role) |
| `Slug` | `String` | Optional | **Constraints**: *Minimum Length*: `1`, *Pattern*: `^[a-z0-9_-]+$` | String getSlug() | setSlug(String slug) |

## Example (as JSON)

```json
{
  "birthday": "birthday6",
  "first_name": "first_name6",
  "hometown": "hometown0",
  "last_name": "last_name4",
  "name": "name6"
}
```

