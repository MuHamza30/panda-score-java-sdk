
# Betting Lo L Game Team

Team's data for a Game

## Structure

`BettingLoLGameTeam`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `BaronKills` | `Integer` | Required | **Constraints**: `>= 0` | Integer getBaronKills() | setBaronKills(Integer baronKills) |
| `Color` | [`LoLTeamColorEnum`](../../doc/models/lo-l-team-color-enum.md) | Required | - | LoLTeamColorEnum getColor() | setColor(LoLTeamColorEnum color) |
| `DragonKills` | `Integer` | Required | **Constraints**: `>= 0` | Integer getDragonKills() | setDragonKills(Integer dragonKills) |
| `FirstBaron` | `Boolean` | Required | - | Boolean getFirstBaron() | setFirstBaron(Boolean firstBaron) |
| `FirstBlood` | `Boolean` | Required | - | Boolean getFirstBlood() | setFirstBlood(Boolean firstBlood) |
| `FirstDragon` | `Boolean` | Required | - | Boolean getFirstDragon() | setFirstDragon(Boolean firstDragon) |
| `FirstHerald` | `Boolean` | Required | - | Boolean getFirstHerald() | setFirstHerald(Boolean firstHerald) |
| `FirstInhibitor` | `Boolean` | Required | - | Boolean getFirstInhibitor() | setFirstInhibitor(Boolean firstInhibitor) |
| `FirstTower` | `Boolean` | Required | - | Boolean getFirstTower() | setFirstTower(Boolean firstTower) |
| `GoldEarned` | `Integer` | Required | **Constraints**: `>= 0` | Integer getGoldEarned() | setGoldEarned(Integer goldEarned) |
| `HeraldKill` | `Integer` | Required | **Constraints**: `>= 0` | Integer getHeraldKill() | setHeraldKill(Integer heraldKill) |
| `InhibitorKills` | `Integer` | Required | **Constraints**: `>= 0` | Integer getInhibitorKills() | setInhibitorKills(Integer inhibitorKills) |
| `TeamId` | `int` | Required | **Constraints**: `>= 1` | int getTeamId() | setTeamId(int teamId) |
| `TeamKills` | `Integer` | Required | **Constraints**: `>= 0` | Integer getTeamKills() | setTeamKills(Integer teamKills) |
| `TowerKills` | `Integer` | Required | **Constraints**: `>= 0` | Integer getTowerKills() | setTowerKills(Integer towerKills) |

## Example (as JSON)

```json
{
  "baron_kills": 210,
  "color": "blue",
  "dragon_kills": 190,
  "first_baron": false,
  "first_blood": false,
  "first_dragon": false,
  "first_herald": false,
  "first_inhibitor": false,
  "first_tower": false,
  "gold_earned": 88,
  "herald_kill": 70,
  "inhibitor_kills": 32,
  "team_id": 122,
  "team_kills": 108,
  "tower_kills": 180
}
```

