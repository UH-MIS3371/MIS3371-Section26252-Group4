# Milestone 4 — AWS Deployment

## Active Deployment

Deployed application:

https://main.dszcwlgff57mb.amplifyapp.com/

## Deployment Configuration

| Component | Configuration |
|---|---|
| AWS Amplify | StudyRoomReservation |
| Amplify Branch | main |
| API Gateway | HTTP API, default stage |
| Lambda | TransactionProcessor |
| Lambda Language | Python |
| AWS Region | us-east-2 |
| Lambda Source | aws/lambda/TransactionProcessor/lambda_function.py |
| DynamoDB Table | StudyRoomReservations |
| Partition Key | reservation_id |

## API Endpoint

https://hqf8dtpys7.execute-api.us-east-2.amazonaws.com/default/TransactionProcessor

## Application Architecture

The frontend is hosted through AWS Amplify. Reservation requests are transmitted through Amazon API Gateway to the TransactionProcessor Lambda function.

Lambda performs authoritative reservation validation, checks existing reservations for conflicts, generates reservation identifiers, and stores transaction outcomes in DynamoDB.

The frontend displays the returned confirmation or rejection information.

## Implemented Functionality

- Required field validation
- Room selection validation
- Reservation date validation
- Capacity enforcement
- Duration restrictions
- Reservation conflict detection
- Unique reservation ID generation
- Persistent reservation storage
- Reservation retrieval
- Confirmation and rejection feedback
- Transaction timestamps

## Deployment Verification

Reservation creation and retrieval were successfully demonstrated on the active Amplify application.

To verify the deployment:

1. Open the deployed application.
2. Enter a synthetic student ID such as TEST-001.
3. Select a room, reservation date, start time, duration, and attendee count.
4. Submit the reservation.
5. Copy the returned reservation ID.
6. Refresh the application.
7. Enter the reservation ID in the Retrieve Reservation section.
8. Verify that the returned reservation details match the original request.

## Previous Deployment

The previous team deployment and its Lambda implementation are retained for reference.

Previous Amplify URL:

https://main.d2pj03nocmnuea.amplifyapp.com/

Previous Lambda source:

aws/lambda/index.mjs

The active deployment documented above uses the TransactionProcessor implementation.

## Known Limitations

- The Python Lambda performs overlap checking before saving reservations but does not guarantee atomic conflict prevention for simultaneous requests.
- Cancellation and automatic completion are not currently implemented.
- Exact facility operating hours have not been specified.
- Full transaction audit history remains partially implemented.
- Not every automated local backend test has been repeated against the active AWS deployment.
