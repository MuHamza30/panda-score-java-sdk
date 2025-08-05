
# Incident of Type Serie

An added or changed serie

## Structure

`IncidentOfTypeSerie`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `ChangeType` | [`IncidentChangeTypeEnum`](../../doc/models/incident-change-type-enum.md) | Required | - | IncidentChangeTypeEnum getChangeType() | setChangeType(IncidentChangeTypeEnum changeType) |
| `Id` | [`IncidentID`](../../doc/models/containers/incident-id.md) | Required | An incident ID | IncidentID getId() | setId(IncidentID id) |
| `ModifiedAt` | `LocalDateTime` | Required | - | LocalDateTime getModifiedAt() | setModifiedAt(LocalDateTime modifiedAt) |
| `Object` | [`Serie`](../../doc/models/serie.md) | Required | A serie, an occurrence of a league event | Serie getObject() | setObject(Serie object) |
| `Type` | `String` | Required, Constant | **Value**: `"serie"` | String getType() | setType(String type) |

## Example (as JSON)

```json
{
  "change_type": "creation",
  "id": 154,
  "modified_at": "2016-03-13T12:52:32.123Z",
  "object": {
    "begin_at": "2016-03-13T12:52:32.123Z",
    "description": "description2",
    "end_at": "2016-03-13T12:52:32.123Z",
    "full_name": "full_name8",
    "id": 32,
    "league": {
      "id": 18,
      "image_url": "image_url4",
      "modified_at": "2016-03-13T12:52:32.123Z",
      "name": "name8",
      "slug": "slug2",
      "url": "url2"
    },
    "league_id": 240,
    "modified_at": "2016-03-13T12:52:32.123Z",
    "name": "name2",
    "season": "season2",
    "slug": "slug4",
    "tier": "tier4",
    "tournaments": [
      {
        "begin_at": "2016-03-13T12:52:32.123Z",
        "end_at": "2016-03-13T12:52:32.123Z",
        "id": 226,
        "league_id": 178,
        "live_supported": false,
        "modified_at": "2016-03-13T12:52:32.123Z",
        "name": "name4",
        "prizepool": "prizepool4",
        "serie_id": 2,
        "slug": "slug2",
        "winner_id": {
          "key1": "val1",
          "key2": "val2"
        },
        "winner_type": "Player"
      }
    ],
    "videogame": "{\"id\":23,\"name\":\"Call of Duty\",\"slug\":\"cod-mw\"}",
    "videogame_title": {
      "id": 106,
      "name": "name4",
      "videogame_id": 20
    },
    "winner_id": {
      "key1": "val1",
      "key2": "val2"
    },
    "winner_type": "Player",
    "year": 2012
  },
  "type": "serie"
}
```

