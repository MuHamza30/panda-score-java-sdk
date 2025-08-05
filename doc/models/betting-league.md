
# Betting League

## Structure

`BettingLeague`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Id` | `int` | Required | **Constraints**: `>= 1` | int getId() | setId(int id) |
| `ImageUrl` | `String` | Required | - | String getImageUrl() | setImageUrl(String imageUrl) |
| `ModifiedAt` | `LocalDateTime` | Required | - | LocalDateTime getModifiedAt() | setModifiedAt(LocalDateTime modifiedAt) |
| `Name` | `String` | Required | - | String getName() | setName(String name) |
| `Series` | [`List<BaseSerie>`](../../doc/models/base-serie.md) | Required | - | List<BaseSerie> getSeries() | setSeries(List<BaseSerie> series) |
| `Slug` | `String` | Required | **Constraints**: *Minimum Length*: `1`, *Pattern*: `^[a-z0-9:_-]+$` | String getSlug() | setSlug(String slug) |
| `Url` | `String` | Required | - | String getUrl() | setUrl(String url) |
| `Videogame` | [`BettingLeagueVideogame`](../../doc/models/containers/betting-league-videogame.md) | Required | - | BettingLeagueVideogame getVideogame() | setVideogame(BettingLeagueVideogame videogame) |

## Example (as JSON)

```json
{
  "id": 2,
  "image_url": "image_url8",
  "modified_at": "2016-03-13T12:52:32.123Z",
  "name": "name2",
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
  "slug": "slug6",
  "url": "url6",
  "videogame": {
    "current_version": "current_version8",
    "id": 1,
    "name": "LoL",
    "slug": "league-of-legends"
  }
}
```

