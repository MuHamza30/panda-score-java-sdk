
# Incident of Type Team

An added or changed team

## Structure

`IncidentOfTypeTeam`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `ChangeType` | [`IncidentChangeTypeEnum`](../../doc/models/incident-change-type-enum.md) | Required | - | IncidentChangeTypeEnum getChangeType() | setChangeType(IncidentChangeTypeEnum changeType) |
| `Id` | [`IncidentID`](../../doc/models/containers/incident-id.md) | Required | An incident ID | IncidentID getId() | setId(IncidentID id) |
| `ModifiedAt` | `LocalDateTime` | Required | - | LocalDateTime getModifiedAt() | setModifiedAt(LocalDateTime modifiedAt) |
| `Object` | [`Team`](../../doc/models/team.md) | Required | - | Team getObject() | setObject(Team object) |
| `Type` | `String` | Required, Constant | **Value**: `"team"` | String getType() | setType(String type) |

## Example (as JSON)

```json
{
  "change_type": "deletion",
  "id": 254,
  "modified_at": "2016-03-13T12:52:32.123Z",
  "object": {
    "acronym": "acronym4",
    "current_videogame": "{\"id\":23,\"name\":\"Call of Duty\",\"slug\":\"cod-mw\"}",
    "id": 32,
    "image_url": "image_url8",
    "location": "location6",
    "modified_at": "2016-03-13T12:52:32.123Z",
    "name": "name2",
    "players": [
      {
        "birth_year": 194.36,
        "birthday": "birthday4",
        "first_name": "first_name4",
        "hometown": "hometown8",
        "id": 44,
        "image_url": "image_url0",
        "last_name": "last_name2",
        "name": "name4",
        "nationality": "nationality2",
        "role": "role2",
        "slug": "slug8"
      }
    ],
    "slug": "slug4"
  },
  "type": "team"
}
```

