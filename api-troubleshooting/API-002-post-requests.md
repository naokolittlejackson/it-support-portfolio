# API-002: HTTP POST Requests and JSON Payloads

## Exercise Overview

- Exercise ID: API-002
- Date: December 4, 2026
- Category: REST API Fundamentals
- Environment: Postman Echo
- Status: Completed

## Objective

Understand how to submit structured JSON data
through an HTTP POST request and validate the
returned response.

## Tools Used

- Postman
- Postman Echo API
- HTTP
- JSON

## Request Configuration

- Method: POST
- Endpoint: https://postman-echo.com/post
- Content-Type: application/json

## Request Payload

```json
{
    "customer_id": 1001,
    "first_name": "Jane",
    "last_name": "Smith",
    "email": "jane@example.com",
    "status": "active"
}
```

## Procedure

1. Configured an HTTP POST request in Postman.
2. Selected raw JSON as the request body format.
3. Entered fictional customer information.
4. Submitted the request to the API.
5. Inspected the HTTP status and response body.
6. Verified that the submitted data was returned
   as a structured JSON object.

## Observed Results

| Metric | Result |
|---|---|
| HTTP Status | 200 OK |
| Response Time | 265 ms |
| Response Size | 1.36 KB |
| Returned Data Type | JSON Object |
| Request Outcome | Successful |

## Key Findings

- POST requests submit data to an API for processing.
- JSON provides a structured format for transmitting data.
- The Content-Type header identifies the payload format.
- Query parameters and request bodies serve different
  purposes.
- HTTP 200 indicates request success but does not
  necessarily confirm database persistence.

## Environment Limitations

Postman Echo returns submitted data without
permanently storing customer records.

This exercise demonstrates API functionality
rather than a production incident.

## Skills Demonstrated

- REST API fundamentals
- HTTP POST requests
- JSON payload configuration
- HTTP header inspection
- API response analysis
- Manual API testing
- Technical documentation

## Conclusion

Successfully configured, executed, and validated
an HTTP POST request containing structured JSON data.
