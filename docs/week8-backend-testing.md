# Week 8 — Independent Backend and Automated Testing

## Backend Implementation

The independent Node.js backend enforces reservation business rules without relying on browser validation.

The processReservation function receives reservation data, evaluates the applicable business rules, and returns a structured confirmation or rejection response.

## Authoritative Business Rules

- Required reservation fields must be completed.
- The selected study room must be valid.
- The reservation date must be valid.
- Attendee count must be between one and six.
- Reservation duration must be 30, 60, 90, or 120 minutes.
- Reservations must end before midnight.
- Reservations cannot overlap an existing confirmed reservation for the same room and date.
- Confirmed reservations must contain standardized transaction fields.

## Automated Test Results

| Test | Scenario | Expected Result | Actual Result | Status |
|---|---|---|---|---|
| W8-01 | Valid reservation | Confirmed | Confirmed | Pass |
| W8-02 | Single attendee | Confirmed | Confirmed | Pass |
| W8-03 | Six attendees | Confirmed | Confirmed | Pass |
| W8-04 | Seven attendees | Rejected | Rejected | Pass |
| W8-05 | Zero attendees | Rejected | Rejected | Pass |
| W8-06 | Fractional attendees | Rejected | Rejected | Pass |
| W8-07 | Missing student ID | Rejected | Rejected | Pass |
| W8-08 | Invalid room | Rejected | Rejected | Pass |
| W8-09 | Invalid date | Rejected | Rejected | Pass |
| W8-10 | Invalid start time | Rejected | Rejected | Pass |
| W8-11 | 30-minute duration | Confirmed | Confirmed | Pass |
| W8-12 | 120-minute duration | Confirmed | Confirmed | Pass |
| W8-13 | 180-minute duration | Rejected | Rejected | Pass |
| W8-14 | Unsupported 45-minute duration | Rejected | Rejected | Pass |
| W8-15 | Reservation crosses midnight | Rejected | Rejected | Pass |
| W8-16 | Inconsistent end time | Rejected | Rejected | Pass |
| W8-17 | Overlapping reservation | Rejected | Rejected | Pass |
| W8-18 | Adjacent reservation | Confirmed | Confirmed | Pass |
| W8-19 | Same time, different room | Confirmed | Confirmed | Pass |
| W8-20 | Same time, different date | Confirmed | Confirmed | Pass |
| W8-21 | Data dictionary field verification | Fields match assertions | Assertions passed | Pass |

## Test Execution

From the repository root:

    cd backend
    npm install
    npm test

## Results

Verification date: November 28, 2026.

Total tests: 21

Passed: 21

Failed: 0

Terminal output:

    All 21 backend tests passed.

## Relevant Source Files

- backend/backend.js
- backend/test-backend.js
- backend/package.json

## Implementation Limitations

The local backend stores confirmed reservations temporarily in memory. These records are cleared when the server restarts.

Persistent reservation storage is handled separately by the deployed AWS Lambda and DynamoDB implementation.

Exact facility operating hours and full transaction audit history remain outstanding requirements.
