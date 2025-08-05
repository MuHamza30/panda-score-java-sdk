
# Market Selection

## Structure

`MarketSelection`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Line` | `String` | Required | - | String getLine() | setLine(String line) |
| `Name` | `String` | Required | - | String getName() | setName(String name) |
| `ParticipantId` | `Object` | Required | - | Object getParticipantId() | setParticipantId(Object participantId) |
| `ParticipantType` | [`OpponentTypeEnum`](../../doc/models/opponent-type-enum.md) | Required | - | OpponentTypeEnum getParticipantType() | setParticipantType(OpponentTypeEnum participantType) |
| `Position` | `int` | Required | **Constraints**: `>= 0` | int getPosition() | setPosition(int position) |
| `Probability` | `double` | Required | **Constraints**: `>= 0`, `<= 1` | double getProbability() | setProbability(double probability) |
| `ProbabilityWithMargin` | `double` | Required | **Constraints**: `>= 0`, `<= 1` | double getProbabilityWithMargin() | setProbabilityWithMargin(double probabilityWithMargin) |
| `Result` | [`SelectionResultEnum`](../../doc/models/selection-result-enum.md) | Required | - | SelectionResultEnum getResult() | setResult(SelectionResultEnum result) |
| `Template` | `String` | Required | - | String getTemplate() | setTemplate(String template) |

## Example (as JSON)

```json
{
  "line": "line8",
  "name": "name6",
  "participant_id": {
    "key1": "val1",
    "key2": "val2"
  },
  "participant_type": "Player",
  "position": 80,
  "probability": 1.0,
  "probability_with_margin": 1.0,
  "result": "lose",
  "template": "template0"
}
```

