
# Error

An error that occurred processing the request

## Structure

`Error`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Code` | [`ErrorCodeEnum`](../../doc/models/error-code-enum.md) | Optional | One of a set of enumerated error codes representing the types of errors that can occur processing a<br>request | ErrorCodeEnum getCode() | setCode(ErrorCodeEnum code) |
| `Message` | `String` | Optional | - | String getMessage() | setMessage(String message) |

## Example (as JSON)

```json
{
  "code": "ENTITY_NOT_FOUND",
  "message": "Param [someParam] has invalid value: invalidValue"
}
```

