
# Time Response

An ISO-8601 time response

## Structure

`TimeResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Errors` | [`List<Error>`](../../doc/models/error.md) | Optional | - | List<Error> getErrors() | setErrors(List<Error> errors) |
| `Data` | `String` | Optional | The time in ISO-8601 format: HHmmss.SSSZ | String getData() | setData(String data) |

## Example (as JSON)

```json
{
  "data": "19:21:38.796217",
  "errors": [
    {
      "code": "PARAMS_MUTUALLY_EXCLUSIVE",
      "message": "message0"
    },
    {
      "code": "PARAMS_MUTUALLY_EXCLUSIVE",
      "message": "message0"
    },
    {
      "code": "PARAMS_MUTUALLY_EXCLUSIVE",
      "message": "message0"
    }
  ]
}
```

