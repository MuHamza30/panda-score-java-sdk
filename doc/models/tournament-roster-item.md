
# Tournament Roster Item

## Structure

`TournamentRosterItem`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Players` | [`List<BasePlayer>`](../../doc/models/base-player.md) | Required | - | List<BasePlayer> getPlayers() | setPlayers(List<BasePlayer> players) |
| `Team` | [`BaseTeam`](../../doc/models/base-team.md) | Required | - | BaseTeam getTeam() | setTeam(BaseTeam team) |

## Example (as JSON)

```json
{
  "players": [
    {
      "birth_year": 194.36,
      "birthday": "birthday4",
      "first_name": "first_name4",
      "hometown": "hometown8",
      "id": 44,
      "image_url": "image_url0",
      "last_name": "last_name2",
      "name": "name4",
      "nationality": "nationality2",
      "role": "role2",
      "slug": "slug8"
    }
  ],
  "team": {
    "acronym": "acronym2",
    "id": 128,
    "image_url": "image_url6",
    "location": "location4",
    "modified_at": "2016-03-13T12:52:32.123Z",
    "name": "name0",
    "slug": "slug4"
  }
}
```

