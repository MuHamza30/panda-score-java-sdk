
# Market

## Structure

`Market`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Id` | `String` | Required | **Constraints**: *Minimum Length*: `1`, *Pattern*: `^[a-z0-9_-]+$` | String getId() | setId(String id) |
| `Line` | `String` | Required | - | String getLine() | setLine(String line) |
| `Margin` | `double` | Required | **Constraints**: `>= 0` | double getMargin() | setMargin(double margin) |
| `Name` | `String` | Required | - | String getName() | setName(String name) |
| `ParticipantId` | `Object` | Required | - | Object getParticipantId() | setParticipantId(Object participantId) |
| `ParticipantType` | [`OpponentTypeEnum`](../../doc/models/opponent-type-enum.md) | Required | - | OpponentTypeEnum getParticipantType() | setParticipantType(OpponentTypeEnum participantType) |
| `Selections` | [`List<MarketSelection>`](../../doc/models/market-selection.md) | Required | - | List<MarketSelection> getSelections() | setSelections(List<MarketSelection> selections) |
| `Status` | [`MarketStatusEnum`](../../doc/models/market-status-enum.md) | Required | - | MarketStatusEnum getStatus() | setStatus(MarketStatusEnum status) |
| `Template` | `String` | Required | - | String getTemplate() | setTemplate(String template) |

## Example (as JSON)

```json
{
  "id": "id0",
  "line": "line2",
  "margin": 110.78,
  "name": "name0",
  "participant_id": {
    "key1": "val1",
    "key2": "val2"
  },
  "participant_type": "Player",
  "selections": [
    {
      "line": "line8",
      "name": "name6",
      "participant_id": {
        "key1": "val1",
        "key2": "val2"
      },
      "participant_type": "Player",
      "position": 60,
      "probability": 1.0,
      "probability_with_margin": 1.0,
      "result": "void",
      "template": "template0"
    }
  ],
  "status": "settled",
  "template": "template4"
}
```

