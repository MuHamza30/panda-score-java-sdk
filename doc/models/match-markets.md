
# Match Markets

## Structure

`MatchMarkets`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Games` | [`List<MatchMarketGame>`](../../doc/models/match-market-game.md) | Required | - | List<MatchMarketGame> getGames() | setGames(List<MatchMarketGame> games) |
| `Id` | `int` | Required | **Constraints**: `>= 1` | int getId() | setId(int id) |
| `Markets` | [`List<Market>`](../../doc/models/market.md) | Required | - | List<Market> getMarkets() | setMarkets(List<Market> markets) |

## Example (as JSON)

```json
{
  "games": [
    {
      "id": 234,
      "markets": [
        {
          "id": "id4",
          "line": "line6",
          "margin": 82.12,
          "name": "name4",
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
          "status": "deactivated",
          "template": "template8"
        }
      ]
    }
  ],
  "id": 188,
  "markets": [
    {
      "id": "id4",
      "line": "line6",
      "margin": 82.12,
      "name": "name4",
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
      "status": "deactivated",
      "template": "template8"
    }
  ]
}
```

