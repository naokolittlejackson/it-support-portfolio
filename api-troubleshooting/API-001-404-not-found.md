# API-001: HTTP 404 Not Found — Incorrect API Endpoint

## Incident Overview

- Incident ID: API-001
- Date: December 4, 2026
- Category: API Troubleshooting
- Environment: Postman Echo
- Incident Type: Simulated Technical Support Incident
- Status: Resolved

## Customer Report

Customer reports being unable to retrieve information
through an API endpoint.

## Tools Used

- Postman
- Postman Echo API
- HTTP
- JSON

## Steps to Reproduce

1. Open Postman.
2. Create a GET request.
3. Enter the following endpoint:
   https://postman-echo.com/gett
4. Send the request.
5. Inspect the HTTP response.

## Observed Results

| Metric | Result |
|---|---|
| HTTP Status | 404 Not Found |
| Response Time | 376 ms |
| Response Size | 745 B |

## Expected Behavior

The valid GET endpoint should return HTTP 200 OK
and a JSON response.

## Investigation

- Confirmed that the server returned an HTTP response.
- Inspected the HTTP status code.
- Compared the failing URL against a previously
  successful request.
- Identified an incorrect endpoint path.

## Root Cause

The API request contained a typographical error
in the endpoint path.

Incorrect: /gett
Correct: /get

## Resolution

1. Corrected the endpoint URL to:
   https://postman-echo.com/get
2. Resubmitted the GET request.
3. Verified that the server returned HTTP 200 OK.
4. Confirmed that a JSON response was returned.

## Resolution Verification

| Metric | Before | After |
|---|---|---|
| HTTP Status | 404 Not Found | 200 OK |
| Response Time | 376 ms | 150 ms |
| Response Size | 745 B | 993 B |

## Preventive Recommendations

- Verify endpoint paths against API documentation.
- Maintain reusable Postman collections.
- Validate request URLs before escalating incidents.
- Document known API errors and resolutions.

## Skills Demonstrated

- REST API troubleshooting
- HTTP GET requests
- HTTP status code interpretation
- JSON response analysis
- Root cause identification
- Incident reproduction
- Resolution verification
- Technical documentation

## Conclusion

The simulated incident was successfully resolved
by correcting the API endpoint path. No server-side
changes were required.
