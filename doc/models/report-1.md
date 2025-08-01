
# Report 1

## Structure

`Report1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ReportID` | `string` | Required | - |
| `ReportName` | `string` | Required | - |
| `ReportTitle` | `string` | Required | - |
| `ReportType` | `string` | Required | - |
| `ReportTitles` | `List<string>` | Required | - |
| `ReportDate` | `string` | Required | - |
| `Rows` | [`List<Row2>`](../../doc/models/row-2.md) | Required | - |
| `UpdatedDateUTC` | `string` | Required | - |
| `Fields` | [`List<Field>`](../../doc/models/field.md) | Required | - |

## Example (as JSON)

```json
{
  "ReportID": "anim sint magna",
  "ReportName": "nostrud id",
  "ReportTitle": "veniam sint laborum irure",
  "ReportType": "reprehenderit Excepteur",
  "ReportTitles": [
    "ut est pariatur",
    "sunt ut sed minim"
  ],
  "ReportDate": "dolore",
  "Rows": [
    {
      "RowType": "Section",
      "Title": "dolore proident in id",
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
    },
    {
      "RowType": "Section",
      "Title": "et dolor",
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
  ],
  "UpdatedDateUTC": "/Date(1573755038314)/",
  "Fields": [
    {
      "FieldID": "ex ea",
      "Description": "mollit ",
      "Value": "Excepteur ad nulla in"
    },
    {
      "FieldID": "pariatur do amet",
      "Description": "eu qui Duis",
      "Value": "ut adipisicing tempor"
    }
  ]
}
```

