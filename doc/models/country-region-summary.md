
# Country Region Summary

Minimal country region info

## Structure

`CountryRegionSummary`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `CountryCode` | `String` | Optional | An ISO-3166 country code | String getCountryCode() | setCountryCode(String countryCode) |
| `FipsCode` | `String` | Optional | The FIPS 10-4 region code | String getFipsCode() | setFipsCode(String fipsCode) |
| `IsoCode` | `String` | Optional | The ISO region code | String getIsoCode() | setIsoCode(String isoCode) |
| `Name` | `String` | Optional | The region name (varies by languageCode) | String getName() | setName(String name) |
| `WikiDataId` | `String` | Optional | The region WikiData id | String getWikiDataId() | setWikiDataId(String wikiDataId) |

## Example (as JSON)

```json
{
  "countryCode": "US",
  "fipsCode": "6",
  "isoCode": "CA",
  "name": "California",
  "wikiDataId": "Q99"
}
```

