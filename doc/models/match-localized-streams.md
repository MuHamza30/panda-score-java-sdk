
# Match Localized Streams

## Structure

`MatchLocalizedStreams`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `English` | [`MatchLocalizedStream`](../../doc/models/match-localized-stream.md) | Required | - | MatchLocalizedStream getEnglish() | setEnglish(MatchLocalizedStream english) |
| `Official` | [`MatchLocalizedStream`](../../doc/models/match-localized-stream.md) | Required | - | MatchLocalizedStream getOfficial() | setOfficial(MatchLocalizedStream official) |
| `Russian` | [`MatchLocalizedStream`](../../doc/models/match-localized-stream.md) | Required | - | MatchLocalizedStream getRussian() | setRussian(MatchLocalizedStream russian) |

## Example (as JSON)

```json
{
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
}
```

