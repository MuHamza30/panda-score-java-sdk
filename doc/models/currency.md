
# Currency

Currency info

## Structure

`Currency`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Code` | `String` | Optional | The ISO-4217 currency code | String getCode() | setCode(String code) |
| `CountryCodes` | `List<String>` | Optional | A list of ISO-3166 country codes of countries supporting this currency | List<String> getCountryCodes() | setCountryCodes(List<String> countryCodes) |
| `Symbol` | `String` | Optional | The currency symbol | String getSymbol() | setSymbol(String symbol) |

## Example (as JSON)

```json
{
  "code": "USD",
  "countryCodes": [
    "PR",
    "MP",
    "IO",
    "FM",
    "PW",
    "GU",
    "BQ",
    "TC",
    "VG",
    "AS",
    "VI",
    "TL",
    "UM",
    "MH",
    "EC",
    "US"
  ],
  "symbol": "$"
}
```

