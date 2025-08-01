
# Row

## Structure

`Row`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `RowType` | `string` | Required | - |
| `Title` | `string` | Required | - |
| `Cells` | [`List<Cell>`](../../doc/models/cell.md) | Required | - |
| `Rows` | [`List<Row1>`](../../doc/models/row-1.md) | Required | - |

## Example (as JSON)

```json
{
  "RowType": "Row",
  "Title": "ullamco sint labore",
  "Cells": [
    {
      "Value": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "Attributes": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      }
    },
    {
      "Value": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "Attributes": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      }
    }
  ],
  "Rows": [
    {
      "RowType": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "Title": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "Cells": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      }
    },
    {
      "RowType": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "Title": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      },
      "Cells": {
        "value": "<Error: Too many levels of nesting to fake this schema>"
      }
    }
  ]
}
```

