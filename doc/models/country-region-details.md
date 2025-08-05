
# Country Region Details

Full country region details

## Structure

`CountryRegionDetails`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Capital` | `String` | Optional | The region's capital city (varies by languageCode) | String getCapital() | setCapital(String capital) |
| `CountryCode` | `String` | Optional | An ISO-3166 country code | String getCountryCode() | setCountryCode(String countryCode) |
| `FipsCode` | `String` | Optional | The FIPS 10-4 region code | String getFipsCode() | setFipsCode(String fipsCode) |
| `IsoCode` | `String` | Optional | The ISO region code | String getIsoCode() | setIsoCode(String isoCode) |
| `Name` | `String` | Optional | The region name (varies by languageCode) | String getName() | setName(String name) |
| `NumCities` | `Integer` | Optional | The number of cities in this region | Integer getNumCities() | setNumCities(Integer numCities) |
| `WikiDataId` | `String` | Optional | The region WikiData id | String getWikiDataId() | setWikiDataId(String wikiDataId) |

## Example (as JSON)

```json
{
  "capital": "Sacramento",
  "countryCode": "US",
  "fipsCode": "6",
  "isoCode": "CA",
  "name": "California",
  "numCities": 1532,
  "wikiDataId": "Q99"
}
```

