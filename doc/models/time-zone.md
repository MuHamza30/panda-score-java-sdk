
# Time Zone

A time-zone

## Structure

`TimeZone`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Id` | `String` | Optional | The time-zone id | String getId() | setId(String id) |
| `Name` | `String` | Optional | The time-zone name | String getName() | setName(String name) |
| `RawUtcOffsetHours` | `Integer` | Optional | The number of hours this time-zone is offset from UTC | Integer getRawUtcOffsetHours() | setRawUtcOffsetHours(Integer rawUtcOffsetHours) |

## Example (as JSON)

```json
{
  "id": "Africa__Abidjan",
  "name": "Greenwich Mean Time",
  "rawUtcOffsetHours": 0
}
```

