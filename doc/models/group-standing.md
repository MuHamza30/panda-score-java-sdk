
# Group Standing

## Structure

`GroupStanding`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Losses` | `int` | Required | **Constraints**: `>= 0` | int getLosses() | setLosses(int losses) |
| `Rank` | `int` | Required | **Constraints**: `>= 0` | int getRank() | setRank(int rank) |
| `Team` | [`BaseTeam`](../../doc/models/base-team.md) | Required | - | BaseTeam getTeam() | setTeam(BaseTeam team) |
| `Ties` | `Integer` | Optional | Only present if ties occured during the tournament<br><br>**Constraints**: `>= 1` | Integer getTies() | setTies(Integer ties) |
| `Total` | `int` | Required | **Constraints**: `>= 0` | int getTotal() | setTotal(int total) |
| `Wins` | `int` | Required | **Constraints**: `>= 0` | int getWins() | setWins(int wins) |

## Example (as JSON)

```json
{
  "losses": 64,
  "rank": 210,
  "team": {
    "acronym": "acronym2",
    "id": 128,
    "image_url": "image_url6",
    "location": "location4",
    "modified_at": "2016-03-13T12:52:32.123Z",
    "name": "name0",
    "slug": "slug4"
  },
  "ties": 250,
  "total": 254,
  "wins": 12
}
```

