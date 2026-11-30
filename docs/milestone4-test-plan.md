# Milestone 4 — Final Test Plan

## Active Deployment

https://main.dszcwlgff57mb.amplifyapp.com/

## Test Matrix

| Test | Scenario | Expected Result | Verification |
|---|---|---|---|
| M4-01 | Valid reservation with 4 attendees | Confirmed | Local browser pass |
| M4-02 | Maximum capacity of 6 attendees | Confirmed | Automated backend pass |
| M4-03 | Capacity exceeded with 7 attendees | Rejected | Automated backend and earlier browser pass |
| M4-04 | Zero attendees | Rejected | Automated backend pass |
| M4-05 | Invalid reservation date | Rejected | Automated backend pass |
| M4-06 | Invalid start time | Rejected | Automated backend pass |
| M4-07 | Maximum duration of 120 minutes | Confirmed | Local browser and automated backend pass |
| M4-08 | Duration exceeding 120 minutes | Rejected | Automated backend and earlier HTTP pass |
| M4-09 | Missing student ID | Rejected | Automated backend pass |
| M4-10 | Invalid room | Rejected | Automated backend pass |
| M4-11 | Overlapping reservation | Rejected | Local browser and automated backend pass |
| M4-12 | Adjacent reservation | Confirmed | Local browser and automated backend pass |
| M4-13 | Create persistent AWS reservation | Confirmed with reservation ID | AWS browser pass |
| M4-14 | Retrieve existing AWS reservation | Saved reservation details displayed | AWS browser pass |
| M4-15 | Retrieve nonexistent reservation ID | Not-found response | Pending AWS verification |

## Automated Backend Results

Verification date: November 28, 2026.

- Total tests: 21
- Passed: 21
- Failed: 0

## HTTP Integration

Local testing verified HTTP 200 confirmation responses, HTTP 400 rejection responses, and structured JSON communication between the frontend and Express backend.

## Persistent Storage

The deployed AWS application stores reservation records in DynamoDB and supports retrieval using the generated reservation identifier.

Reservation creation and retrieval were successfully demonstrated.

## Testing Instructions

Use synthetic student identifiers such as TEST-001.

Select available future reservation dates and time slots to prevent unintended conflicts with previously saved test reservations.

## Verification Scope

Automated backend tests, local browser tests, and AWS deployment tests are reported separately.

Local test results do not automatically establish that identical scenarios passed on AWS.

Earlier testing performed against the previous team deployment is separate from verification of the active deployment.
