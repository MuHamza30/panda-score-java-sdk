
# Live Event

## Structure

`LiveEvent`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `BeginAt` | `LocalDateTime` | Required | - | LocalDateTime getBeginAt() | setBeginAt(LocalDateTime beginAt) |
| `EndAt` | `LocalDateTime` | Required | - | LocalDateTime getEndAt() | setEndAt(LocalDateTime endAt) |
| `Game` | [`VideogameSlugEnum`](../../doc/models/videogame-slug-enum.md) | Required | A videogame slug | VideogameSlugEnum getGame() | setGame(VideogameSlugEnum game) |
| `Id` | `int` | Required | **Constraints**: `>= 1` | int getId() | setId(int id) |
| `IsActive` | `boolean` | Required | Whether event is active | boolean getIsActive() | setIsActive(boolean isActive) |
| `StreamUrl` | `String` | Required | - | String getStreamUrl() | setStreamUrl(String streamUrl) |
| `TournamentId` | `int` | Required | **Constraints**: `>= 1` | int getTournamentId() | setTournamentId(int tournamentId) |

## Example (as JSON)

```json
{
  "begin_at": "2016-03-13T12:52:32.123Z",
  "end_at": "2016-03-13T12:52:32.123Z",
  "game": "rl",
  "id": 28,
  "is_active": false,
  "stream_url": "stream_url0",
  "tournament_id": 118
}
```

