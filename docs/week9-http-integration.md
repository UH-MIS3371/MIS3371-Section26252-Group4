# Week 9 — Local HTTP and JSON Integration

## Implementation

The Study Room Reservation System uses an Express server to connect the browser interface to the independent Node.js backend.

The frontend sends reservation requests using the Fetch API. The Express server receives JSON request data and forwards it to the processReservation function for authoritative validation.

## Communication Flow

1. The student completes the reservation form.
2. The frontend checks the required inputs.
3. The frontend sends an HTTP POST request.
4. Express receives and parses the JSON request.
5. The independent backend evaluates the business rules.
6. Express returns a structured JSON response.
7. The frontend displays the confirmation or rejection.

## Local Endpoint

Method: POST

URL: http://localhost:3000/api/reservations

Content-Type: application/json

## HTTP Response Handling

| HTTP Status | Meaning |
|---|---|
| 200 | Reservation successfully confirmed |
| 400 | Reservation rejected or invalid request |
| 500 | Unexpected server error |

## Integration Test Results

| Test | Scenario | Expected Result | Actual Result | Status |
|---|---|---|---|---|
| W9-01 | Valid reservation | HTTP 200 and confirmation | HTTP 200 and confirmation | Pass |
| W9-02 | Duration greater than 120 minutes | HTTP 400 and rejection reason | HTTP 400 and rejection reason | Pass |
| W9-03 | JSON response inspection | Structured reservation data | JSON response received | Pass |
| W9-04 | Seven attendees | Frontend blocks submission | Submission blocked | Pass |
| W9-05 | Overlapping reservation | Reservation rejected | Rejection displayed | Pass |
| W9-06 | Adjacent reservation | Reservation confirmed | Confirmation displayed | Pass |

The first four cases were verified during earlier corrective testing. Overlapping and adjacent reservation behavior was verified through the updated local application.

## Running the Application

From the repository root:

    cd backend
    npm install
    npm test
    npm start

Open http://localhost:3000 in a browser.

## Verification

Verification date: November 28, 2026.

All 21 independent backend tests passed.

Browser testing confirmed that the frontend communicates with the local backend and displays the returned reservation outcomes.

Browser developer tools were used to inspect the HTTP request, response status, and JSON response.

## Relevant Source Files

- src/app.js
- src/index.html
- backend/server.js
- backend/backend.js
- backend/test-backend.js
- backend/package.json

## Limitations

Local reservation records are stored temporarily in memory and cleared when the server restarts.

Persistent reservation storage and retrieval are handled by the deployed AWS application.

Not every automated backend scenario was separately repeated through the browser.
