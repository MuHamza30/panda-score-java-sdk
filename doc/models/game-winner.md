
# Game Winner

## Structure

`GameWinner`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Id` | `Object` | Required | - | Object getId() | setId(Object id) |
| `Type` | [`OpponentTypeEnum`](../../doc/models/opponent-type-enum.md) | Required | - | OpponentTypeEnum getType() | setType(OpponentTypeEnum type) |

## Example (as JSON)

```json
{
  "id": {
    "key1": "val1",
    "key2": "val2"
  },
  "type": "Player"
}
```

