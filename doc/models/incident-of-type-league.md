
# Incident of Type League

An added or changed league

## Structure

`IncidentOfTypeLeague`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `ChangeType` | [`IncidentChangeTypeEnum`](../../doc/models/incident-change-type-enum.md) | Required | - | IncidentChangeTypeEnum getChangeType() | setChangeType(IncidentChangeTypeEnum changeType) |
| `Id` | [`IncidentID`](../../doc/models/containers/incident-id.md) | Required | An incident ID | IncidentID getId() | setId(IncidentID id) |
| `ModifiedAt` | `LocalDateTime` | Required | - | LocalDateTime getModifiedAt() | setModifiedAt(LocalDateTime modifiedAt) |
| `Object` | [`League`](../../doc/models/league.md) | Required | - | League getObject() | setObject(League object) |
| `Type` | `String` | Required, Constant | **Value**: `"league"` | String getType() | setType(String type) |

## Example (as JSON)

```json
{
  "change_type": "update",
  "id": 4,
  "modified_at": "2016-03-13T12:52:32.123Z",
  "object": {
    "id": 32,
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
    "slug": "slug4",
    "url": "url6",
    "videogame": {
      "current_version": "current_version8",
      "id": 1,
      "name": "LoL",
      "slug": "league-of-legends"
    }
  },
  "type": "league"
}
```

