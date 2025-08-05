
# Betting CSGO Game Round Team

Team's data for a Round

## Structure

`BettingCSGOGameRoundTeam`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Outcome` | [`CSGOOutcomeEnum`](../../doc/models/csgo-outcome-enum.md) | Required | - | CSGOOutcomeEnum getOutcome() | setOutcome(CSGOOutcomeEnum outcome) |
| `Round` | `int` | Required | **Constraints**: `>= 1` | int getRound() | setRound(int round) |
| `TeamId` | `int` | Required | **Constraints**: `>= 1` | int getTeamId() | setTeamId(int teamId) |
| `Terrorist` | `boolean` | Required | For Counter Strike: Global Offensive: whether team is on T side | boolean getTerrorist() | setTerrorist(boolean terrorist) |
| `Winner` | `boolean` | Required | For Counter Strike: Global Offensive: whether team has won the round | boolean getWinner() | setWinner(boolean winner) |

## Example (as JSON)

```json
{
  "outcome": "planted_eliminated",
  "round": 32,
  "team_id": 214,
  "terrorist": false,
  "winner": false
}
```

