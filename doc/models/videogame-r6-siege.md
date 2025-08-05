
# Videogame R6 Siege

## Structure

`VideogameR6siege`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `CurrentVersion` | `String` | Required | **Constraints**: *Pattern*: `^[0-9]+\.[0-9]+\.[0-9]+$` | String getCurrentVersion() | setCurrentVersion(String currentVersion) |
| `Id` | `int` | Required, Constant | **Value**: `24` | int getId() | setId(int id) |
| `Leagues` | [`List<VideogameLeague>`](../../doc/models/videogame-league.md) | Required | - | List<VideogameLeague> getLeagues() | setLeagues(List<VideogameLeague> leagues) |
| `Name` | `String` | Required, Constant | **Value**: `"Rainbow 6 Siege"` | String getName() | setName(String name) |
| `Slug` | `String` | Required, Constant | **Value**: `"r6-siege"` | String getSlug() | setSlug(String slug) |

## Example (as JSON)

```json
{
  "current_version": "current_version8",
  "id": 24,
  "leagues": [
    {
      "id": 232,
      "image_url": "image_url6",
      "modified_at": "2016-03-13T12:52:32.123Z",
      "name": "name0",
      "series": [
        {
          "begin_at": "2016-03-13T12:52:32.123Z",
          "description": "description6",
          "end_at": "2016-03-13T12:52:32.123Z",
          "full_name": "full_name0",
          "id": 244,
          "league_id": 196,
          "modified_at": "2016-03-13T12:52:32.123Z",
          "name": "name4",
          "season": "season4",
          "slug": "slug2",
          "tier": "tier6",
          "winner_id": {
            "key1": "val1",
            "key2": "val2"
          },
          "winner_type": "Player",
          "year": 2012
        }
      ],
      "slug": "slug4",
      "url": "url4"
    }
  ],
  "name": "Rainbow 6 Siege",
  "slug": "r6-siege"
}
```

