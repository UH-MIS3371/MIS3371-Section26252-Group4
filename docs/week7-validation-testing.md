# Week 7 — Frontend Validation and Submit Enforcement

## Business Rules

1. A study room reservation must have between one and six attendees.
2. A reservation must not exceed 120 minutes.
3. Required reservation fields must be completed before submission.
4. Invalid requests must be blocked rather than only displaying advisory feedback.

## Implementation

The frontend provides immediate capacity feedback when the attendee count changes. The submission handler also checks the reservation inputs before sending a request to the backend.

The backend independently enforces critical business rules.

## Test Matrix

| Test | Input | Expected Result | Verification |
|---|---|---|---|
| W7-01 | 1 attendee | Accepted | Automated backend pass |
| W7-02 | 4 attendees | Accepted | Browser pass |
| W7-03 | 6 attendees | Accepted | Automated backend pass |
| W7-04 | 7 attendees | Submission blocked | Earlier browser pass |
| W7-05 | 0 attendees | Rejected | Automated backend pass |
| W7-06 | 120-minute duration | Accepted | Browser pass |
| W7-07 | 180-minute duration | Rejected | Automated backend pass |
| W7-08 | Missing student ID | Rejected | Automated backend pass |

## Correction Summary

The original capacity feedback was advisory. The revised frontend prevents invalid capacity requests from being submitted.

Application-tier validation also independently rejects invalid attendee counts and reservation durations.

## Verification Date

November 28, 2026.

The results above distinguish browser verification from automated backend testing. Remaining frontend scenarios require separate browser verification.

## Relevant Source Files

- src/app.js
- src/index.html
- backend/backend.js
- backend/test-backend.js
