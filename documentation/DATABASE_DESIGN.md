# Smart Commute: Database Design

## Design principles

- PostgreSQL is the authoritative store for business data.
- User login identity is separate from student, parent, and driver profile data.
- Planned allocations are separate from actual trips.
- Attendance has one row per student per trip, with explicit boarding and drop-off state.
- Route stops have a stable ordered sequence.
- Parent access is represented by an explicit relationship, not inferred from usernames.
- Store timestamps as timezone-aware UTC values and render them in the client’s configured time zone.

## Entity relationship overview

```mermaid
erDiagram
    USERS ||--o| STUDENTS : has
    USERS ||--o| PARENTS : has
    USERS ||--o| DRIVERS : has
    PARENTS ||--o{ PARENT_STUDENT : links
    STUDENTS ||--o{ PARENT_STUDENT : linked_to
    BUSES ||--o{ BUS_ASSIGNMENTS : assigned
    DRIVERS ||--o{ BUS_ASSIGNMENTS : assigned
    ROUTES ||--o{ BUS_ASSIGNMENTS : assigned
    ROUTES ||--|{ ROUTE_STOPS : contains
    STUDENTS ||--o{ STUDENT_TRANSPORT : receives
    ROUTES ||--o{ STUDENT_TRANSPORT : assigned_to
    ROUTE_STOPS ||--o{ STUDENT_TRANSPORT : pickup
    ROUTE_STOPS ||--o{ STUDENT_TRANSPORT : dropoff
    BUS_ASSIGNMENTS ||--o{ TRIPS : produces
    BUSES ||--o{ TRIPS : serves
    DRIVERS ||--o{ TRIPS : drives
    ROUTES ||--o{ TRIPS : follows
    TRIPS ||--o{ QR_TOKENS : issues
    STUDENTS ||--o{ ATTENDANCE : records
    TRIPS ||--o{ ATTENDANCE : contains
    ROUTE_STOPS ||--o{ ATTENDANCE : pickup
    ROUTE_STOPS ||--o{ ATTENDANCE : dropoff
    FEEDBACK_CAMPAIGNS ||--o{ FEEDBACK : receives
    STUDENTS ||--o{ FEEDBACK : submits
    USERS ||--o{ ANNOUNCEMENTS : publishes
    USERS ||--o{ NOTIFICATIONS : receives
    USERS ||--o{ INCIDENT_REPORTS : reports
    TRIPS o|--o{ INCIDENT_REPORTS : relates_to

    USERS {
        uuid id PK
        varchar username UK
        varchar password_hash
        varchar role
        boolean enabled
        boolean must_change_password
    }
    STUDENTS {
        uuid id PK
        uuid user_id FK
        varchar usn UK
        varchar department
    }
    PARENTS {
        uuid id PK
        uuid user_id FK
        varchar display_name
    }
    DRIVERS {
        uuid id PK
        uuid user_id FK
        varchar license_number UK
        varchar phone
    }
    BUSES {
        uuid id PK
        varchar registration_number UK
        integer capacity
        varchar status
    }
    ROUTES {
        uuid id PK
        varchar route_code UK
        varchar name
        varchar status
    }
    ROUTE_STOPS {
        uuid id PK
        uuid route_id FK
        integer stop_order
        varchar name
        time scheduled_time
    }
    BUS_ASSIGNMENTS {
        uuid id PK
        uuid bus_id FK
        uuid driver_id FK
        uuid route_id FK
        timestamptz starts_at
        timestamptz ends_at
        varchar shift
    }
    STUDENT_TRANSPORT {
        uuid id PK
        uuid student_id FK
        uuid route_id FK
        uuid pickup_stop_id FK
        uuid drop_stop_id FK
        date effective_from
        date effective_to
    }
    TRIPS {
        uuid id PK
        uuid assignment_id FK
        uuid bus_id FK
        uuid driver_id FK
        uuid route_id FK
        varchar direction
        varchar status
        timestamptz started_at
        timestamptz ended_at
    }
    QR_TOKENS {
        uuid id PK
        uuid trip_id FK
        uuid stop_id FK
        varchar action
        varchar token_hash UK
        timestamptz expires_at
    }
    ATTENDANCE {
        uuid id PK
        uuid student_id FK
        uuid trip_id FK
        timestamptz checked_in_at
        timestamptz checked_out_at
        uuid pickup_stop_id FK
        uuid drop_stop_id FK
    }
```

The diagram omits some join and communication detail for readability. The sections below are the proposed logical schema, not generated SQL.

## Core tables

### users

One authentication identity per account.

- id: UUID primary key.
- username: unique, normalized uppercase string.
- password_hash: BCrypt hash; never plaintext.
- role: ADMIN, DRIVER, STUDENT, or PARENT.
- enabled: account access flag.
- must_change_password: blocks normal app access until first password update.
- created_at, updated_at, last_login_at.

Constraints: unique username; role check; username not nullable. A user has at most one corresponding role profile. Admin users may have no profile row.

### students

- id: UUID primary key.
- user_id: unique FK to users.
- usn: unique, matches the approved student username.
- full_name, department, semester, phone/email as approved.
- transport_enabled: whether transport access is active.

The first cohort validation range is 4MH23IS001 through 4MH23IS120. Do not assume all 120 accounts are active or that sample names/contact details are available.

### parents

- id: UUID primary key.
- user_id: unique FK to users.
- full_name and approved contact fields.

### parent_student

Many-to-many link with parent_id and student_id as a composite unique key. Add relationship type, primary_contact, verified_at, and created_at if needed. A student can have multiple guardians; one parent can link multiple students.

The table supports siblings, but the login convention does not fully define whether a parent has one account per child or one account for a household. Resolve that product rule before account-import behavior is implemented.

### drivers

- id: UUID primary key.
- user_id: unique FK to users.
- full_name, phone, license_number, license_valid_to, and availability/status fields as approved.
- license_number unique where present.

### buses

- id: UUID primary key.
- registration_number: unique.
- model, seating_capacity, status (ACTIVE, STANDBY, MAINTENANCE, INACTIVE).
- created_at, updated_at.

Check seating_capacity > 0. Capacity validation compares active student transport assignments against the trip/route allocation.

### routes

- id: UUID primary key.
- route_code: unique.
- name, start_location, destination, estimated_duration, distance_km, active/status.
- created_at, updated_at.

### route_stops

- id: UUID primary key.
- route_id: FK to routes.
- stop_order: positive integer.
- name, location_text, optional latitude/longitude, scheduled_time.
- Unique (route_id, stop_order).

Coordinates are optional for core QR attendance. A stop must belong to the route referenced by the student's transport record and trip.

### bus_assignments

Represents a planned bus/driver/route/shift allocation, not a completed commute.

- id: UUID primary key.
- bus_id, driver_id, route_id: foreign keys.
- shift/direction and starts_at/ends_at validity window.
- status (PLANNED, ACTIVE, CANCELLED, COMPLETED).
- created_by user and timestamps.

Validate starts_at < ends_at. Prevent overlapping active windows for the same bus or driver. Use a transaction with suitable locking plus PostgreSQL exclusion constraints where practical; service-only checks can race when two admins save at the same time. An assignment may create multiple actual trips over different service dates.

### student_transport

History of each student's route and stop allocation.

- id: UUID primary key.
- student_id, route_id, pickup_stop_id, drop_stop_id: foreign keys.
- effective_from and optional effective_to.
- active/status and created_by.

Both stops must belong to the assigned route, and pickup/drop ordering must be valid. Prevent overlapping active transport windows for a student. Keep previous rows for history rather than overwriting the old assignment.

## Trip and attendance tables

### trips

A trip is one actual run for a service date and direction/shift.

- id: UUID primary key.
- assignment_id: FK to the planned bus assignment.
- bus_id, driver_id, route_id: references copied onto the actual trip as an operational snapshot, so later allocation edits do not rewrite historical trip identity.
- service_date, direction (MORNING/EVENING), status (SCHEDULED/IN_PROGRESS/COMPLETED/CANCELLED).
- scheduled_start_at, started_at, ended_at.
- started_by and ended_by user references where useful.

A driver can start only an assigned trip within the valid window. Only one active trip should exist for a conflicting bus/driver at a time.

### qr_tokens

- id: UUID primary key.
- trip_id: FK to trips.
- stop_id: FK to route_stops.
- action: BOARDING or DROPOFF.
- token_hash: unique hash of a cryptographically random opaque payload.
- issued_at, expires_at, revoked_at.
- issued_by driver user or trip identity.

The raw QR payload is returned to the driver app once and is not stored. A rotating token can be used by multiple eligible students while displayed; attendance uniqueness and state checks prevent each student from repeating a transition. Add indexes on trip_id, expires_at, and token_hash. Revoke outstanding tokens when a trip ends or the driver changes stop/action.

### attendance

One row per student per trip.

- id: UUID primary key.
- student_id and trip_id: foreign keys.
- checked_in_at and checked_out_at.
- pickup_stop_id and drop_stop_id: route stop foreign keys.
- status may be derived from timestamps; if persisted, constrain its allowed transitions.

Constraints and rules:

- Unique (student_id, trip_id) prevents duplicate trip attendance.
- Check-out requires a previous check-in.
- Check-out time must be after check-in time.
- Pickup and drop stops must belong to the trip route.
- The attendance service locks the row or uses an atomic conditional update to handle simultaneous scans.
- Bus and driver are obtained by joining trips; avoid duplicating those values in attendance.

## Communication and support tables

### feedback_campaigns

- id, title, description, start_at, end_at, status, created_by.
- Scope may be all students, selected routes, or selected students.
- Add feedback_campaign_routes and feedback_campaign_students join tables for targeted campaigns.

### feedback

- id, campaign_id, student_id, optional trip_id/route_id, category, rating, comment, status, created_at, resolved_by, resolved_at.
- Enforce one feedback submission per student per campaign if that is the intended policy.
- Validate campaign active window and target eligibility on the server.

### announcements

- id, title, body, category, urgency, status (DRAFT/PUBLISHED/ARCHIVED), publish_at, expires_at, created_by.
- Add announcement_roles, announcement_routes, and/or announcement_recipients join tables for role, route, or individual targeting.
- Validate that audience scope is defined and that only authorized admins publish.

### notifications

- id, recipient_user_id, type, title, body, related_entity_type/id, created_at, read_at.
- delivery_status, attempts, last_attempt_at, delivered_at, and safe error code/message for FCM retry state.
- Keep notification history even when push delivery fails.

### incident_reports

- id, reporter_user_id, optional student_id and trip_id, category, description, status (SUBMITTED/UNDER_REVIEW/RESOLVED), created_at, assigned_admin_id, resolution_note, resolved_at.
- Restrict report visibility to the reporter, linked parent, assigned driver/admin, according to policy.

### Supporting auth tables

Consider password_reset_tokens and refresh_sessions if the chosen JWT lifecycle uses them. Persist only hashed secret tokens, enforce expiry, and revoke after use. These support the reset and logout flows shown in the designs.

## Relationship and constraint summary

| Rule | Enforcement |
| --- | --- |
| Username is unique and role is stored on the server | users unique constraint and authentication service |
| Parent only sees linked children | parent_student join plus service authorization |
| Stop sequence is unique in a route | unique (route_id, stop_order) |
| Pickup/drop stops match student's route | service validation and, where feasible, composite FK design |
| Bus/driver allocations do not overlap | transactional service validation plus database-level range exclusion/locking |
| Student allocation periods do not overlap | date-range constraint or transactional lock |
| Student attends a trip at most once | unique (student_id, trip_id) |
| Drop-off follows check-in | conditional transactional update and check constraint |
| Expired or revoked QR tokens fail | server-side token hash lookup and expiry/revocation validation |
| User-facing deletion preserves history | deactivate/archive buses, drivers, routes, and accounts used by trips |

## Indexing and retention

Recommended indexes include:

- users(username).
- students(usn), parent_student(parent_id), parent_student(student_id).
- bus_assignments(bus_id, starts_at, ends_at), bus_assignments(driver_id, starts_at, ends_at).
- student_transport(student_id, effective_from, effective_to).
- trips(service_date, status), trips(driver_id, service_date).
- qr_tokens(token_hash), qr_tokens(trip_id, expires_at).
- attendance(trip_id, checked_in_at), attendance(student_id, trip_id).
- notifications(recipient_user_id, created_at, read_at).
- feedback(campaign_id, status, created_at).

Define a retention policy for location data, attendance, notification payloads, and audit events before production. The current core release does not need continuous location history.

