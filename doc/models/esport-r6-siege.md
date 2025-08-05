
# Esport R6 Siege

## Structure

`EsportR6siege`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `CurrentVersion` | `String` | Required | **Constraints**: *Pattern*: `^[0-9]+\.[0-9]+\.[0-9]+$` | String getCurrentVersion() | setCurrentVersion(String currentVersion) |
| `Id` | `int` | Required, Constant | **Value**: `24` | int getId() | setId(int id) |
| `Name` | `String` | Required, Constant | **Value**: `"Rainbow 6 Siege"` | String getName() | setName(String name) |
| `Series` | [`List<BettingSerie>`](../../doc/models/betting-serie.md) | Required | - | List<BettingSerie> getSeries() | setSeries(List<BettingSerie> series) |
| `Slug` | `String` | Required, Constant | **Value**: `"r6-siege"` | String getSlug() | setSlug(String slug) |

## Example (as JSON)

```json
{
  "current_version": "current_version6",
  "id": 24,
  "name": "Rainbow 6 Siege",
  "series": [
    {
      "begin_at": "2016-03-13T12:52:32.123Z",
      "description": "description6",
      "end_at": "2016-03-13T12:52:32.123Z",
      "full_name": "full_name0",
      "id": 244,
      "league_id": 196,
      "league_image_url": "league_image_url0",
      "league_name": "league_name8",
      "modified_at": "2016-03-13T12:52:32.123Z",
      "name": "name4",
      "season": "season4",
      "slug": "slug2",
      "tier": "tier6",
      "videogame": "{\"id\":25,\"name\":\"FIFA\",\"slug\":\"fifa\"}",
      "winner_id": {
        "key1": "val1",
        "key2": "val2"
      },
      "winner_type": "Player",
      "year": 2012
    }
  ],
  "slug": "r6-siege"
}
```

