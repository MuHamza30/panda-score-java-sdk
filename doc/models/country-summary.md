
# Country Summary

Minimal country info

## Structure

`CountrySummary`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Code` | `String` | Optional | The ISO-3166 country code | String getCode() | setCode(String code) |
| `CurrencyCodes` | `List<String>` | Optional | A list of supported ISO-4217 currency codes | List<String> getCurrencyCodes() | setCurrencyCodes(List<String> currencyCodes) |
| `Name` | `String` | Optional | The country name (varies by languageCode) | String getName() | setName(String name) |
| `WikiDataId` | `String` | Optional | The country WikiData id | String getWikiDataId() | setWikiDataId(String wikiDataId) |

## Example (as JSON)

```json
{
  "code": "US",
  "currencyCodes": [
    "USD"
  ],
  "name": "United States",
  "wikiDataId": "Q30"
}
```

