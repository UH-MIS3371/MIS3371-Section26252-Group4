# Milestone 4 — Individual Demonstration Checklist

## Deployed Application

https://main.dszcwlgff57mb.amplifyapp.com/

## Introduction

- Introduce yourself and the Study Room Reservation System.
- Explain the presentation, application logic, and data tiers.
- Identify AWS Amplify, API Gateway, Lambda, and DynamoDB.

## Valid Reservation

- Open the deployed application.
- Enter a synthetic student ID such as TEST-001.
- Select Library 201.
- Select an available future reservation date.
- Select a start time.
- Select a duration of 60 minutes.
- Enter four attendees.
- Submit the reservation.
- Display the confirmation and generated reservation ID.

## Persistent Reservation Retrieval

- Copy the generated reservation ID.
- Refresh the application.
- Enter the ID in the Retrieve Reservation section.
- Retrieve the saved transaction.
- Verify that the stored information matches the original request.

## Boundary Testing

- Submit a reservation with six attendees.
- Select a duration of 120 minutes.
- Verify that a valid, available reservation is accepted.

## Invalid Reservation Testing

- Enter seven attendees and verify capacity enforcement.
- Attempt to submit a request with missing required information.
- Explain that the duration selector restricts reservations to 30, 60, 90, or 120 minutes.
- Submit an overlapping reservation and inspect the returned response.
- Attempt to retrieve a nonexistent reservation ID.

## Backend Explanation

- Explain independent application-tier validation.
- Describe how the end time is calculated.
- Explain reservation overlap detection.
- Describe how Lambda stores reservation records in DynamoDB.
- Explain how reservation IDs support retrieval.

## Conclusion

Summarize the completed transaction flow, validation rules, persistent storage, and reservation retrieval.

## Recording Requirements

- Show your face and screen.
- Display the actual deployed application URL.
- Demonstrate real reservation transactions.
- Explain the system behavior.
- Report actual observed results.
- Use synthetic student identifiers.

## Verification Notes

This checklist describes demonstration procedures and expected behavior. It does not establish that every listed scenario has been successfully executed against the active AWS deployment.
