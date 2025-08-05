
# Player

## Structure

`Player`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `BirthYear` | `Double` | Optional | **Constraints**: `>= 0` | Double getBirthYear() | setBirthYear(Double birthYear) |
| `Birthday` | `String` | Optional | - | String getBirthday() | setBirthday(String birthday) |
| `CurrentTeam` | [`BaseTeam`](../../doc/models/base-team.md) | Required | - | BaseTeam getCurrentTeam() | setCurrentTeam(BaseTeam currentTeam) |
| `CurrentVideogame` | [`CurrentVideogameEnum`](../../doc/models/current-videogame-enum.md) | Required | - | CurrentVideogameEnum getCurrentVideogame() | setCurrentVideogame(CurrentVideogameEnum currentVideogame) |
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
  "birth_year": 15.66,
  "birthday": "birthday6",
  "current_team": {
    "acronym": "acronym0",
    "id": 154,
    "image_url": "image_url4",
    "location": "location2",
    "modified_at": "2016-03-13T12:52:32.123Z",
    "name": "name8",
    "slug": "slug2"
  },
  "current_videogame": "{\"id\":25,\"name\":\"FIFA\",\"slug\":\"fifa\"}",
  "first_name": "first_name6",
  "hometown": "hometown0",
  "id": 54,
  "image_url": "image_url2",
  "last_name": "last_name4",
  "name": "name6",
  "nationality": "nationality4",
  "role": "role0",
  "slug": "slug0"
}
```

