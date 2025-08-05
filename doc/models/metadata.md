
# Metadata

Result metadata (currently only associated with collection results)

## Structure

`Metadata`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `CurrentOffset` | `Long` | Optional | The zero-ary offset into the results (0 is the first result) | Long getCurrentOffset() | setCurrentOffset(Long currentOffset) |
| `TotalCount` | `Long` | Optional | The total number of results across pages | Long getTotalCount() | setTotalCount(Long totalCount) |

## Example (as JSON)

```json
{
  "currentOffset": 0,
  "totalCount": 100
}
```

