
# Incident of Type Tournament

An added or changed tournament

## Structure

`IncidentOfTypeTournament`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `ChangeType` | [`IncidentChangeTypeEnum`](../../doc/models/incident-change-type-enum.md) | Required | - | IncidentChangeTypeEnum getChangeType() | setChangeType(IncidentChangeTypeEnum changeType) |
| `Id` | [`IncidentID`](../../doc/models/containers/incident-id.md) | Required | An incident ID | IncidentID getId() | setId(IncidentID id) |
| `ModifiedAt` | `LocalDateTime` | Required | - | LocalDateTime getModifiedAt() | setModifiedAt(LocalDateTime modifiedAt) |
| `Object` | [`Tournament`](../../doc/models/tournament.md) | Required | - | Tournament getObject() | setObject(Tournament object) |
| `Type` | `String` | Required, Constant | **Value**: `"tournament"` | String getType() | setType(String type) |

## Example (as JSON)

```json
{
  "change_type": "creation",
  "id": 100,
  "modified_at": "2016-03-13T12:52:32.123Z",
  "object": {
    "begin_at": "2016-03-13T12:52:32.123Z",
    "end_at": "2016-03-13T12:52:32.123Z",
    "expected_roster": [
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
    ],
    "id": 32,
    "league": {
      "id": 18,
      "image_url": "image_url4",
      "modified_at": "2016-03-13T12:52:32.123Z",
      "name": "name8",
      "slug": "slug2",
      "url": "url2"
    },
    "league_id": 240,
    "live_supported": false,
    "matches": [
      {
        "begin_at": "2016-03-13T12:52:32.123Z",
        "detailed_stats": false,
        "draw": false,
        "end_at": "2016-03-13T12:52:32.123Z",
        "forfeit": false,
        "game_advantage": {
          "key1": "val1",
          "key2": "val2"
        },
        "id": 168,
        "live": {
          "opens_at": "2016-03-13T12:52:32.123Z",
          "supported": false,
          "url": "url2"
        },
        "live_embed_url": "live_embed_url0",
        "match_type": "best_of",
        "modified_at": "2016-03-13T12:52:32.123Z",
        "name": "name2",
        "number_of_games": 128,
        "official_stream_url": "official_stream_url6",
        "original_scheduled_at": "2016-03-13T12:52:32.123Z",
        "rescheduled": false,
        "scheduled_at": "2016-03-13T12:52:32.123Z",
        "slug": "slug4",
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
        "tournament_id": 2,
        "winner_id": {
          "key1": "val1",
          "key2": "val2"
        }
      }
    ],
    "modified_at": "2016-03-13T12:52:32.123Z",
    "name": "name2",
    "prizepool": "prizepool2",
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
    "serie_id": 196,
    "slug": "slug4",
    "teams": [
      {
        "acronym": "acronym0",
        "id": 82,
        "image_url": "image_url4",
        "location": "location2",
        "modified_at": "2016-03-13T12:52:32.123Z",
        "name": "name8",
        "slug": "slug8"
      }
    ],
    "videogame": "{\"id\":23,\"name\":\"Call of Duty\",\"slug\":\"cod-mw\"}",
    "winner_id": {
      "key1": "val1",
      "key2": "val2"
    },
    "winner_type": "Player"
  },
  "type": "tournament"
}
```

