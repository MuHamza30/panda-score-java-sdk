
# Stream

## Structure

`Stream`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `EmbedUrl` | `String` | Required | - | String getEmbedUrl() | setEmbedUrl(String embedUrl) |
| `Language` | [`StreamLanguageEnum`](../../doc/models/stream-language-enum.md) | Required | Language alpha-2 code according to ISO 649-1 standard. | StreamLanguageEnum getLanguage() | setLanguage(StreamLanguageEnum language) |
| `Main` | `boolean` | Required | Whether it is the main stream. Main stream is always official. | boolean getMain() | setMain(boolean main) |
| `Official` | `boolean` | Required | Whether it is an official broadcast. | boolean getOfficial() | setOfficial(boolean official) |
| `RawUrl` | `String` | Required | URL to the stream on host website. | String getRawUrl() | setRawUrl(String rawUrl) |

## Example (as JSON)

```json
{
  "embed_url": "embed_url2",
  "language": "si",
  "main": false,
  "official": false,
  "raw_url": "raw_url2"
}
```

