
# Populated Place Summary

Minimal populated-place info

## Structure

`PopulatedPlaceSummary`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Country` | `String` | Optional | The country name (varies by languageCode) | String getCountry() | setCountry(String country) |
| `CountryCode` | `String` | Optional | The ISO-3166 country code | String getCountryCode() | setCountryCode(String countryCode) |
| `Distance` | `Double` | Optional | Included if this is the result of a distance query | Double getDistance() | setDistance(Double distance) |
| `Id` | `Integer` | Optional | The place GeoDB native id | Integer getId() | setId(Integer id) |
| `Latitude` | `Double` | Optional | The place latittude (-90.0 to 90.0) | Double getLatitude() | setLatitude(Double latitude) |
| `Longitude` | `Double` | Optional | The place longitude (-180.0 to 180.0) | Double getLongitude() | setLongitude(Double longitude) |
| `Name` | `String` | Optional | The place name (varies by languageCode) | String getName() | setName(String name) |
| `Population` | `Integer` | Optional | The place population | Integer getPopulation() | setPopulation(Integer population) |
| `Region` | `String` | Optional | The region name (varies by languageCode) | String getRegion() | setRegion(String region) |
| `RegionCode` | `String` | Optional | The ISO or FIPS region code | String getRegionCode() | setRegionCode(String regionCode) |
| `Type` | [`PopulatedPlaceTypeEnum`](../../doc/models/populated-place-type-enum.md) | Optional | One of a set of enumerated populated-place types known by the service (currently only level-2 admin divisions and<br>cities) | PopulatedPlaceTypeEnum getType() | setType(PopulatedPlaceTypeEnum type) |
| `WikiDataId` | `String` | Optional | The place WikiData id | String getWikiDataId() | setWikiDataId(String wikiDataId) |

## Example (as JSON)

```json
{
  "country": "United States of America",
  "countryCode": "US",
  "id": 123214,
  "latitude": 40.67,
  "longitude": -73.94,
  "name": "New York City",
  "region": "New York",
  "regionCode": "NY",
  "type": "CITY",
  "wikiDataId": "Q60",
  "distance": 57.2
}
```

