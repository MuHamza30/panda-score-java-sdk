
# Base Player

## Structure

`BasePlayer`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `BirthYear` | `Double` | Required | **Constraints**: `>= 0` | Double getBirthYear() | setBirthYear(Double birthYear) |
| `Birthday` | `String` | Required | - | String getBirthday() | setBirthday(String birthday) |
| `FirstName` | `String` | Required | - | String getFirstName() | setFirstName(String firstName) |
| `Hometown` | `String` | Required | - | String getHometown() | setHometown(String hometown) |
| `Id` | `int` | Required | **Constraints**: `>= 1` | int getId() | setId(int id) |
| `ImageUrl` | `String` | Required | - | String getImageUrl() | setImageUrl(String imageUrl) |
| `LastName` | `String` | Required | - | String getLastName() | setLastName(String lastName) |
| `Name` | `String` | Required | - | String getName() | setName(String name) |
| `Nationality` | `String` | Required | - | String getNationality() | setNationality(String nationality) |
| `Role` | `String` | Required | - | String getRole() | setRole(String role) |
| `Slug` | `String` | Required | **Constraints**: *Minimum Length*: `1`, *Pattern*: `^[a-z0-9_-]+$` | String getSlug() | setSlug(String slug) |

## Example (as JSON)

```json
{
  "birth_year": 56.1,
  "birthday": "birthday0",
  "first_name": "first_name0",
  "hometown": "hometown4",
  "id": 46,
  "image_url": "image_url6",
  "last_name": "last_name8",
  "name": "name0",
  "nationality": "nationality8",
  "role": "role6",
  "slug": "slug6"
}
```

