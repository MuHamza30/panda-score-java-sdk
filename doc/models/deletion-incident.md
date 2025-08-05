
# Deletion Incident

## Structure

`DeletionIncident`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `ChangeType` | `String` | Required, Constant | **Value**: `"deletion"` | String getChangeType() | setChangeType(String changeType) |
| `Id` | [`IncidentID`](../../doc/models/containers/incident-id.md) | Required | An incident ID | IncidentID getId() | setId(IncidentID id) |
| `ModifiedAt` | `LocalDateTime` | Required | - | LocalDateTime getModifiedAt() | setModifiedAt(LocalDateTime modifiedAt) |
| `Object` | [`DeletionObject`](../../doc/models/deletion-object.md) | Required | - | DeletionObject getObject() | setObject(DeletionObject object) |
| `Type` | [`IncidentTypeEnum`](../../doc/models/incident-type-enum.md) | Required | - | IncidentTypeEnum getType() | setType(IncidentTypeEnum type) |

## Example (as JSON)

```json
{
  "change_type": "deletion",
  "id": 88,
  "modified_at": "2016-03-13T12:52:32.123Z",
  "object": {
    "deleted_at": "2016-03-13T12:52:32.123Z",
    "reason": "String3",
    "videogame_id": 23
  },
  "type": "team"
}
```

