
# Report

## Structure

`Report`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ReportID` | `string` | Required | - |
| `ReportName` | `string` | Required | - |
| `ReportTitle` | `string` | Required | - |
| `ReportType` | `string` | Required | - |
| `ReportTitles` | `List<string>` | Required | - |
| `ReportDate` | `string` | Required | - |
| `Rows` | [`List<Row>`](../../doc/models/row.md) | Required | - |
| `UpdatedDateUTC` | `string` | Required | - |
| `Fields` | [`List<Field>`](../../doc/models/field.md) | Required | - |

## Example (as JSON)

```json
{
  "ReportID": "velit veniam proident aliqua sunt",
  "ReportName": "consectetur dolor aute",
  "ReportTitle": "et Ut",
  "ReportType": "nisi dolor sit commodo",
  "ReportTitles": [
    "irure elit consequat Excepteur",
    "sint veniam elit sunt"
  ],
  "ReportDate": "ut mollit in fugiat",
  "Rows": [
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
    },
    {
      "RowType": "Section",
      "Title": "exercitation Duis",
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
      "FieldID": "labore Duis incididunt",
      "Description": "esse consequat",
      "Value": "quis ex eu ullamco"
    },
    {
      "FieldID": "dolor aliqua sed ea",
      "Description": "id",
      "Value": "veniam occaecat"
    }
  ]
}
```

