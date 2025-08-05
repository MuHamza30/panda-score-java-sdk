
# Live

## Structure

`Live`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Endpoints` | [`List<LiveEndpoint>`](../../doc/models/live-endpoint.md) | Required | - | List<LiveEndpoint> getEndpoints() | setEndpoints(List<LiveEndpoint> endpoints) |
| `Event` | [`LiveEvent`](../../doc/models/live-event.md) | Required | - | LiveEvent getEvent() | setEvent(LiveEvent event) |
| `Match` | [`Match`](../../doc/models/match.md) | Required | - | Match getMatch() | setMatch(Match match) |

## Example (as JSON)

```json
{
  "endpoints": [
    {
      "begin_at": "2016-03-13T12:52:32.123Z",
      "expected_begin_at": "2016-03-13T12:52:32.123Z",
      "last_active": 92,
      "match_id": 188,
      "open": false,
      "type": "events",
      "url": "url2"
    }
  ],
  "event": {
    "begin_at": "2016-03-13T12:52:32.123Z",
    "end_at": "2016-03-13T12:52:32.123Z",
    "game": "rl",
    "id": 242,
    "is_active": false,
    "stream_url": "stream_url6",
    "tournament_id": 76
  },
  "match": {
    "begin_at": "2016-03-13T12:52:32.123Z",
    "detailed_stats": false,
    "draw": false,
    "end_at": "2016-03-13T12:52:32.123Z",
    "forfeit": false,
    "game_advantage": {
      "key1": "val1",
      "key2": "val2"
    },
    "games": [
      {
        "begin_at": "2016-03-13T12:52:32.123Z",
        "complete": false,
        "detailed_stats": false,
        "end_at": "2016-03-13T12:52:32.123Z",
        "finished": false,
        "forfeit": false,
        "id": 234,
        "length": 218,
        "match_id": 58,
        "position": 86,
        "status": "finished",
        "video_url": "video_url8",
        "winner": {
          "id": {
            "key1": "val1",
            "key2": "val2"
          },
          "type": "Player"
        },
        "winner_type": "Player"
      }
    ],
    "id": 170,
    "league": {
      "id": 18,
      "image_url": "image_url4",
      "modified_at": "2016-03-13T12:52:32.123Z",
      "name": "name8",
      "slug": "slug2",
      "url": "url2"
    },
    "league_id": 122,
    "live": {
      "opens_at": "2016-03-13T12:52:32.123Z",
      "supported": false,
      "url": "url2"
    },
    "live_embed_url": "live_embed_url8",
    "match_type": "first_to",
    "modified_at": "2016-03-13T12:52:32.123Z",
    "name": "name0",
    "number_of_games": 130,
    "official_stream_url": "official_stream_url4",
    "opponents": [
      {
        "opponent": {
          "birth_year": 56.1,
          "birthday": "birthday0",
          "first_name": "first_name0",
          "hometown": "hometown4",
          "id": 46,
          "image_url": "image_url6",
          "last_name": "last_name8",
          "name": "name0",
          "nationality": "nationality8",
          "role": "role6",
          "slug": "slug6"
        },
        "type": "Player"
      }
    ],
    "original_scheduled_at": "2016-03-13T12:52:32.123Z",
    "rescheduled": false,
    "results": [
      {
        "score": 64,
        "team_id": 152
      },
      {
        "score": 64,
        "team_id": 152
      }
    ],
    "scheduled_at": "2016-03-13T12:52:32.123Z",
    "serie": {
      "begin_at": "2016-03-13T12:52:32.123Z",
      "description": "description2",
      "end_at": "2016-03-13T12:52:32.123Z",
      "full_name": "full_name8",
      "id": 84,
      "league_id": 36,
      "modified_at": "2016-03-13T12:52:32.123Z",
      "name": "name2",
      "season": "season2",
      "slug": "slug6",
      "tier": "tier4",
      "winner_id": {
        "key1": "val1",
        "key2": "val2"
      },
      "winner_type": "Player",
      "year": 2012
    },
    "serie_id": 58,
    "slug": "slug6",
    "status": "postponed",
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
    "tournament": {
      "begin_at": "2016-03-13T12:52:32.123Z",
      "end_at": "2016-03-13T12:52:32.123Z",
      "id": 86,
      "league_id": 38,
      "live_supported": false,
      "modified_at": "2016-03-13T12:52:32.123Z",
      "name": "name4",
      "prizepool": "prizepool6",
      "serie_id": 142,
      "slug": "slug2",
      "winner_id": {
        "key1": "val1",
        "key2": "val2"
      },
      "winner_type": "Player"
    },
    "tournament_id": 4,
    "videogame": "{\"id\":20,\"name\":\"PUBG\",\"slug\":\"pubg\"}",
    "videogame_version": {
      "current": false,
      "name": "name4"
    },
    "winner": {
      "key1": "val1",
      "key2": "val2"
    },
    "winner_id": {
      "key1": "val1",
      "key2": "val2"
    }
  }
}
```

