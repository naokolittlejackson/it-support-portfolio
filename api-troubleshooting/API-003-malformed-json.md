# API-003: Malformed JSON and HTTP 500 Troubleshooting

## Incident Overview

- Incident ID: API-003
- Date: December 4, 2026
- Category: REST API Troubleshooting
- Environment: JSONPlaceholder
- Priority: Medium (simulated)
- Status: Resolved

## Problem Description

A POST request containing customer information failed
with HTTP 500 Internal Server Error.

The objective was to investigate the failure, identify
the root cause, and restore successful API communication.

## Tools Used

- Postman
- JSONPlaceholder REST API
- HTTP
- JSON

## Request Configuration

- Method: POST
- Endpoint: https://jsonplaceholder.typicode.com/posts
- Content-Type: application/json

## Steps to Reproduce

1. Configure a POST request in Postman.
2. Enter a JSON payload containing customer information.
3. Omit the comma after the first_name value.
4. Submit the request.
5. Inspect the HTTP status and response body.

## Invalid Request Payload

```json
{
    "customer_id": 1001,
    "first_name": "Jane"
    "last_name": "Smith",
    "email": "jane@example.com",
    "status": "active"
}
```

## Observed Error

- HTTP Status: 500 Internal Server Error
- Response Time: 310 ms
- Response Size: 1.58 KB

### Error Message

```text
SyntaxError: Expected ',' or '}' after property
value in JSON at position 56 (line 4 column 5)
```

## Investigation

1. Examined the HTTP response status.
2. Reviewed the server-side stack trace.
3. Identified a JSON parsing exception.
4. Inspected the request payload.
5. Located the missing comma after the first_name value.
6. Isolated malformed JSON as the cause of the failure.

## Root Cause

A missing comma between JSON properties prevented
the server from successfully parsing the request body.

Although malformed JSON is a client-side error,
the API returned HTTP 500 Internal Server Error
instead of HTTP 400 Bad Request.

## Resolution

Restored the missing comma after the first_name value.

The endpoint, HTTP method, and remaining payload
values were unchanged to isolate the root cause.

## Corrected Request Payload

```json
{
    "customer_id": 1001,
    "first_name": "Jane",
    "last_name": "Smith",
    "email": "jane@example.com",
    "status": "active"
}
```

## Successful Response

```json
{
    "customer_id": 1001,
    "first_name": "Jane",
    "last_name": "Smith",
    "email": "jane@example.com",
    "status": "active",
    "id": 101
}
```

## Resolution Verification

| Metric | Before | After |
|---|---|---|
| HTTP Status | 500 Internal Server Error | 201 Created |
| Response Time | 310 ms | 292 ms |
| Response Size | 1.58 KB | 1.15 KB |
| JSON Syntax | Invalid | Valid |
| Request Outcome | Failed | Successful |

## Preventive Recommendations

- Validate JSON syntax before submitting API requests.
- Implement automated API response validation.
- Inspect response bodies alongside HTTP status codes.
- Configure server-side error handling to return
  appropriate HTTP status codes.
- Avoid exposing internal stack traces in production
  API responses.

## Skills Demonstrated

- REST API troubleshooting
- HTTP error investigation
- Stack trace interpretation
- JSON syntax debugging
- Fault isolation
- Root cause analysis
- Resolution verification
- Technical documentation

## Environment Limitations

This was a controlled troubleshooting exercise,
not a production incident.

JSONPlaceholder simulates resource creation without
permanently storing submitted records.

## Conclusion

Successfully reproduced, investigated, and resolved
an HTTP 500 error triggered by malformed JSON.

The exercise demonstrated the importance of examining
both HTTP status codes and detailed error messages
when investigating API failures.
