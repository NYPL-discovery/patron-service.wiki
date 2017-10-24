## Endpoints

### GET /api/v0.1/patrons

**Query parameters**
| Parameter(s) | Type    | Description |
|--------------|:-------:|-------------|
| id           | string  | Optional. ID of the patron provided by the ILS. |
| barcode      | string  | Optional. Barcode number of the record provided by the ILS. |
| email        | string  | Optional. Valid email address. |

Example: ```?id=123451```

**Patron response**

Example:
```
{
  "data": {
    [
      "id": 483,
      "updatedDate": "2016-01-07T02:32:51Z",
      "createdDate": "2016-01-07T02:32:51Z",
      "emails": [
        "email@example.com"
      ],
      "fixedFields": [],
      "varFields": []
    ]
  },
  "count": 1,
  "statusCode": 200,
  "debugInfo": {}
}
```

### GET /api/v0.1/patrons/{id}

**Patron response**

Example:
```
{
  "data": {
    "id": 483,
    "updatedDate": "2016-01-07T02:32:51Z",
    "createdDate": "2016-01-07T02:32:51Z",
    "emails": [
      "email@example.com"
    ],
    "fixedFields": [],
    "varFields": []
  },
  "count": 1,
  "statusCode": 200,
  "debugInfo": {}
}
```

## Authorization

OAuth 2.0 scopes are defined according to NYPL's security standards. Scopes are assigned to each client and must be sent via authorization header for each request.

## Error Responses

Specific error responses should be returned according to NYPL's coding standards.

All responses should be in the following format when returned:
```
{
   "statusCode": 400,
   "type": "error-type",
   "message": "An error occurred.",
   "error": [],
   "debugInfo": []
}
```
### 4XX

* 401 Unauthorized: indicates a missing or expired token.
* 404 Not Found: returned for GET requests when records are not found matching criteria sent. Corresponds to NCIP Message "Unknown Item" response.

### 5XX

* 500 Internal Server Error: catchall for uncaught 500 errors or specific internal errors returned.
* 503 Service Unavailable: returned when dependent services are not available such as other APIs, streams or databases.