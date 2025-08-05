
# Videogame Title

## Structure

`VideogameTitle`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Id` | `int` | Required | **Constraints**: `>= 1` | int getId() | setId(int id) |
| `Name` | `String` | Required | - | String getName() | setName(String name) |
| `VideogameId` | [`VideogameIDEnum`](../../doc/models/videogame-id-enum.md) | Required | A videogame ID | VideogameIDEnum getVideogameId() | setVideogameId(VideogameIDEnum videogameId) |

## Example (as JSON)

```json
{
  "id": 138,
  "name": "name0",
  "videogame_id": 25
}
```

