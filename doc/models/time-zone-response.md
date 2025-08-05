
# Time Zone Response

A time-zone

## Structure

`TimeZoneResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Errors` | [`List<Error>`](../../doc/models/error.md) | Optional | - | List<Error> getErrors() | setErrors(List<Error> errors) |
| `Id` | `String` | Optional | The time-zone id | String getId() | setId(String id) |
| `Name` | `String` | Optional | The time-zone name | String getName() | setName(String name) |
| `RawUtcOffsetHours` | `Integer` | Optional | The number of hours this time-zone is offset from UTC | Integer getRawUtcOffsetHours() | setRawUtcOffsetHours(Integer rawUtcOffsetHours) |

## Example (as JSON)

```json
{
  "data": {
    "id": "America__Marigot",
    "name": "Atlantic Standard Time",
    "rawUtcOffsetHours": -4
  },
  "errors": [
    {
      "code": "PARAMS_MUTUALLY_EXCLUSIVE",
      "message": "message0"
    }
  ],
  "id": "id8",
  "name": "name8",
  "rawUtcOffsetHours": 110
}
```

