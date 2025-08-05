
# Incident of Type Player

An added or changed player

## Structure

`IncidentOfTypePlayer`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `ChangeType` | [`IncidentChangeTypeEnum`](../../doc/models/incident-change-type-enum.md) | Required | - | IncidentChangeTypeEnum getChangeType() | setChangeType(IncidentChangeTypeEnum changeType) |
| `Id` | [`IncidentID`](../../doc/models/containers/incident-id.md) | Required | An incident ID | IncidentID getId() | setId(IncidentID id) |
| `ModifiedAt` | `LocalDateTime` | Required | - | LocalDateTime getModifiedAt() | setModifiedAt(LocalDateTime modifiedAt) |
| `Object` | [`Player`](../../doc/models/player.md) | Required | - | Player getObject() | setObject(Player object) |
| `Type` | `String` | Required, Constant | **Value**: `"player"` | String getType() | setType(String type) |

## Example (as JSON)

```json
{
  "change_type": "deletion",
  "id": 18,
  "modified_at": "2016-03-13T12:52:32.123Z",
  "object": {
    "birth_year": 40.88,
    "birthday": "birthday2",
    "current_team": {
      "acronym": "acronym0",
      "id": 154,
      "image_url": "image_url4",
      "location": "location2",
      "modified_at": "2016-03-13T12:52:32.123Z",
      "name": "name8",
      "slug": "slug2"
    },
    "current_videogame": "{\"id\":23,\"name\":\"Call of Duty\",\"slug\":\"cod-mw\"}",
    "first_name": "first_name2",
    "hometown": "hometown6",
    "id": 32,
    "image_url": "image_url8",
    "last_name": "last_name0",
    "name": "name2",
    "nationality": "nationality0",
    "role": "role4",
    "slug": "slug4"
  },
  "type": "player"
}
```

