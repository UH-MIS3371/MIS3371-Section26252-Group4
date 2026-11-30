# Data Dictionary — Study Room Reservation

| Field | Meaning | Type | Req? | Source | Rule / Constraint | Example |
|---|---|---|---|---|---|---|
| reservation_id | Stable identifier for the reservation transaction | String | Yes | System-assigned | Unique and immutable | RSV-10482 |
| student_id | Identifier for the student making the reservation | String | Yes | User-entered | Cannot be blank; campus-login integration is outside scope | TEST-001 |
| room_id | Identifier for selected study room | String | Yes at confirmation | User selection | Must reference a valid room | library-201 |
| reservation_date | Date of reservation | Date | Yes | User-entered | Must be a valid calendar date | 2026-12-21 |
| start_time | Reservation start time | Time | Yes | User-entered | Must use HH:MM format and occur before end_time | 14:00 |
| end_time | Reservation end time | Time | Yes | Derived | Calculated from start_time plus duration_minutes | 15:30 |
| duration_minutes | Length of reservation | Integer | Yes | User-selected | Must be 30, 60, 90, or 120 minutes | 90 |
| status | Current transaction state | Enum / String | Yes | System-assigned | Submitted, Confirmed, Rejected, Cancelled, or Completed | Confirmed |
| created_at | When the official Submitted transaction was created | Timestamp | Yes | System-assigned | Set when the reservation ID is generated | 2026-11-28 14:00 |
| updated_at | Most recent transaction update time | Timestamp | Yes | System-assigned | Updated on each persisted change | 2026-11-28 14:01 |
| confirmed_at | When reservation entered Confirmed state | Timestamp | Conditional | System-assigned | Required when status = Confirmed | 2026-11-28 14:01 |
| cancelled_at | When reservation entered Cancelled state | Timestamp | Conditional | System-assigned | Required when status = Cancelled | 2026-11-29 09:12 |
| rejected_at | When reservation entered Rejected state | Timestamp | Conditional | System-assigned | Required when status = Rejected | 2026-11-28 14:01 |
| rejection_reason | Explanation of the authoritative rule that failed | Text | Conditional | Application-assigned | Required when status = Rejected | Requested room is no longer available |
| party_size | Number of students expected | Integer | Yes | User-entered | Must be a whole number between 1 and 6 | 4 |
| room_capacity | Maximum room occupancy | Integer | Yes | Derived / reference | Selected room capacity must be greater than or equal to party_size | 6 |
| availability_result | Result of availability validation | Boolean | Yes before confirmation | Derived | Must be true to confirm | true |
| last_modified_by | Actor responsible for latest persisted change | String | Yes | System-assigned | Student or system identifier | student:TEST-001 |

## Authoritative Application-Tier Business Rule

A reservation may enter **Confirmed** only if the selected room is still available for the entire requested time interval and the request satisfies overlap, capacity, and time rules. Otherwise, the official Submitted transaction must enter **Rejected** with a rejection reason.

The application calculates the reservation end time using the selected start time and duration. Reservations cannot exceed 120 minutes or extend to or beyond midnight. Overlapping reservations for the same room and date are rejected.

## Audit Requirement

The system must preserve the reservation ID, state/status changes, rejection reason when applicable, timestamps, and the actor responsible for persisted changes so transaction history can be reconstructed.

## Implementation Notes

- The frontend uses camelCase request fields.
- The application tier converts request fields into standardized snake_case transaction fields.
- The local backend uses temporary in-memory reservation storage.
- The deployed AWS application uses DynamoDB for persistent storage and reservation retrieval.
- Cancelled and Completed remain documented design states but are not currently implemented.
- Exact facility operating hours have not been specified.
- Full audit history preservation remains a design requirement and is only partially implemented.
