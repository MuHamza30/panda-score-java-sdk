
# Bracket Standing

## Structure

`BracketStanding`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `LastMatch` | [`BaseMatch`](../../doc/models/base-match.md) | Required | - | BaseMatch getLastMatch() | setLastMatch(BaseMatch lastMatch) |
| `Rank` | `int` | Required | **Constraints**: `>= 0` | int getRank() | setRank(int rank) |
| `Team` | [`BaseTeam`](../../doc/models/base-team.md) | Required | - | BaseTeam getTeam() | setTeam(BaseTeam team) |

## Example (as JSON)

```json
{
  "last_match": {
    "begin_at": "2016-03-13T12:52:32.123Z",
    "detailed_stats": false,
    "draw": false,
    "end_at": "2016-03-13T12:52:32.123Z",
    "forfeit": false,
    "game_advantage": {
      "key1": "val1",
      "key2": "val2"
    },
    "id": 14,
    "live": {
      "opens_at": "2016-03-13T12:52:32.123Z",
      "supported": false,
      "url": "url2"
    },
    "live_embed_url": "live_embed_url2",
    "match_type": "first_to",
    "modified_at": "2016-03-13T12:52:32.123Z",
    "name": "name4",
    "number_of_games": 230,
    "official_stream_url": "official_stream_url8",
    "original_scheduled_at": "2016-03-13T12:52:32.123Z",
    "rescheduled": false,
    "scheduled_at": "2016-03-13T12:52:32.123Z",
    "slug": "slug8",
    "status": "finished",
    "streams": {
      "english": {
        "embed_url": "embed_url4",
        "raw_url": "raw_url4"
      },
      "official": {
        "embed_url": "embed_url8",
        "raw_url": "raw_url8"
      },
      "russian": {
        "embed_url": "embed_url0",
        "raw_url": "raw_url0"
      }
    },
    "streams_list": [
      {
        "embed_url": "embed_url2",
        "language": "km",
        "main": false,
        "official": false,
        "raw_url": "raw_url2"
      }
    ],
    "tournament_id": 104,
    "winner_id": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "rank": 216,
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

