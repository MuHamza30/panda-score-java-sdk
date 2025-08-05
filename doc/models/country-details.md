
# Country Details

Full country details

## Structure

`CountryDetails`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `CallingCode` | `String` | Optional | The country dialing prefix | String getCallingCode() | setCallingCode(String callingCode) |
| `Code` | `String` | Optional | The ISO-3166 country code | String getCode() | setCode(String code) |
| `CurrencyCodes` | `List<String>` | Optional | A list of supported ISO-4217 currency codes | List<String> getCurrencyCodes() | setCurrencyCodes(List<String> currencyCodes) |
| `FlagImageUri` | `String` | Optional | The country flag image | String getFlagImageUri() | setFlagImageUri(String flagImageUri) |
| `Name` | `String` | Optional | The country name (varies by languageCode) | String getName() | setName(String name) |
| `NumRegions` | `Integer` | Optional | The number of regions in this country | Integer getNumRegions() | setNumRegions(Integer numRegions) |
| `WikiDataId` | `String` | Optional | The country WikiData id | String getWikiDataId() | setWikiDataId(String wikiDataId) |

## Example (as JSON)

```json
{
  "callingCode": "+1",
  "code": "US",
  "currencyCodes": [
    "USD"
  ],
  "flagImageUri": "http://commons.wikimedia.org/wiki/Special:FilePath/Flag%20of%20the%20United%20States.svg",
  "name": "United States",
  "numRegions": 56,
  "wikiDataId": "Q30"
}
```

