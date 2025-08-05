
# Deletion Object

## Structure

`DeletionObject`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `DeletedAt` | `LocalDateTime` | Required | - | LocalDateTime getDeletedAt() | setDeletedAt(LocalDateTime deletedAt) |
| `Reason` | [`IncidentDeletionReason`](../../doc/models/containers/incident-deletion-reason.md) | Required | - | IncidentDeletionReason getReason() | setReason(IncidentDeletionReason reason) |
| `VideogameId` | [`VideogameIDEnum`](../../doc/models/videogame-id-enum.md) | Required | A videogame ID | VideogameIDEnum getVideogameId() | setVideogameId(VideogameIDEnum videogameId) |

## Example (as JSON)

```json
{
  "deleted_at": "2016-03-13T12:52:32.123Z",
  "reason": "String1",
  "videogame_id": 20
}
```

