# Smart Commute: API Design

## API conventions

- Base path: /api/v1.
- Transport: HTTPS with JSON request and response bodies.
- Authentication: bearer access token in the Authorization header, except login/refresh/password recovery.
- Role and identity come from the validated token and server-side account. The request body never chooses a role.
- Use request/response DTOs, Bean Validation, pagination for lists, and consistent errors.
- Timestamps are ISO 8601 UTC values; the client formats them for Asia/Kolkata.
- List endpoints should accept page, size, sort, and appropriate filters.
- Use stable identifiers (UUIDs) in resource paths, not array positions.

## Error shape

Use Spring ProblemDetail or an equivalent stable JSON envelope:

```json
{
  "type": "about:blank",
  "title": "Conflict",
  "status": 409,
  "code": "ATTENDANCE_ALREADY_CHECKED_IN",
  "detail": "Boarding has already been recorded for this trip.",
  "traceId": "request-correlation-id"
}
```

Do not return stack traces, password hashes, raw QR tokens, or internal database errors.

## Authentication and account endpoints

| Method | Path | Access | Purpose |
| --- | --- | --- | --- |
| POST | /auth/login | Public | Verify username/password and issue tokens plus server-derived role summary |
| POST | /auth/refresh | Refresh token | Rotate/refresh access token |
| POST | /auth/logout | Authenticated | Revoke current refresh session |
| POST | /auth/password/change | Authenticated | Change password, including required first-login change |
| POST | /auth/password/forgot | Public, rate limited | Start reset using an approved recovery channel |
| POST | /auth/password/reset | Reset token | Complete reset with single-use token |

Example login response:

```json
{
  "accessToken": "signed-short-lived-token",
  "refreshToken": "opaque-or-signed-refresh-token",
  "tokenType": "Bearer",
  "expiresIn": 900,
  "user": {
    "id": "uuid",
    "username": "4MH23IS001",
    "role": "STUDENT",
    "mustChangePassword": false
  }
}
```

The role is informational for navigation; it is still checked by Spring Security on every protected request.

## Admin endpoints

All paths below require ADMIN unless noted.

| Method | Path | Purpose |
| --- | --- | --- |
| GET | /admin/dashboard | Counts and operational summary |
| GET, POST | /admin/buses | List and create buses |
| GET, PATCH, DELETE | /admin/buses/{busId} | Read/update/deactivate a bus |
| GET, POST | /admin/routes | List and create routes |
| GET, PATCH, DELETE | /admin/routes/{routeId} | Read/update/deactivate route |
| PUT | /admin/routes/{routeId}/stops | Replace or update ordered route stops |
| GET, POST | /admin/drivers | List and create driver accounts |
| GET, PATCH | /admin/drivers/{driverId} | Read/update driver profile/status |
| GET, POST | /admin/students | List and create/import student records |
| POST | /admin/students/import | Validate and import CSV rows |
| GET, PATCH | /admin/students/{studentId} | Read/update student profile |
| PUT | /admin/students/{studentId}/transport | Create/update dated route and stop assignment |
| GET, POST | /admin/parents | List and create parent accounts/links |
| PUT, DELETE | /admin/parents/{parentId}/children/{studentId} | Link/unlink child, subject to policy |
| GET, POST | /admin/allocations | List and create planned bus/driver/route allocations |
| PATCH | /admin/allocations/{allocationId} | Change/cancel planned allocation |
| GET, POST | /admin/trips | List and schedule trips |
| GET | /admin/trips/{tripId} | Trip detail and status |
| GET | /admin/attendance | Filter attendance by date, route, trip, student, and status |
| GET | /admin/feedback | Review feedback queue |
| PATCH | /admin/feedback/{feedbackId} | Update resolution status |
| GET, POST | /admin/feedback-campaigns | List/create campaigns and audience scope |
| PATCH | /admin/feedback-campaigns/{campaignId} | Edit, activate, close campaign |
| GET, POST | /admin/announcements | List/create announcements |
| PATCH | /admin/announcements/{announcementId} | Edit, publish, archive |
| GET | /admin/reports/attendance | Attendance summary/export data |
| GET | /admin/reports/fleet | Fleet utilization report |
| GET | /admin/incidents | Review and filter incident reports |
| PATCH | /admin/incidents/{incidentId} | Assign or resolve an incident report |

DELETE operations on history-bearing resources should normally deactivate or archive records instead of physically deleting them.

## Driver endpoints

| Method | Path | Access | Purpose |
| --- | --- | --- | --- |
| GET | /driver/me | DRIVER | Driver profile and current assignment |
| GET | /driver/trips | DRIVER | Trips assigned to the authenticated driver |
| GET | /driver/trips/{tripId} | DRIVER | Trip, route, stops, and roster summary |
| POST | /driver/trips/{tripId}/start | DRIVER | Start only a valid assigned trip |
| POST | /driver/trips/{tripId}/qr-tokens | DRIVER | Issue/rotate a short-lived token for current stop and action |
| GET | /driver/trips/{tripId}/attendance | DRIVER | Roster and boarding/drop-off state |
| POST | /driver/trips/{tripId}/end | DRIVER | End trip with outstanding attendance summary/exception confirmation |
| GET | /driver/trips/history | DRIVER | Completed trip history |

Every driver operation verifies that the trip belongs to the authenticated driver. The QR endpoint accepts only a valid route stop and allowed action.

## Student endpoints

| Method | Path | Access | Purpose |
| --- | --- | --- | --- |
| GET | /student/me | STUDENT | Authenticated student's profile |
| GET | /student/transport | STUDENT | Active route, bus, driver, pickup/drop stops |
| POST | /attendance/scan | STUDENT | Validate QR and record the next permitted attendance transition |
| GET | /student/attendance | STUDENT | Own attendance history |
| GET | /student/announcements | STUDENT | Announcements visible to this student |
| GET | /student/feedback-campaigns | STUDENT | Active campaigns for this student's audience |
| POST | /student/feedback | STUDENT | Submit feedback within campaign window |

Student identity is taken from the access token; do not accept a studentId in the scan body as the authority.

Example scan request:

```json
{
  "qrPayload": "opaque-random-value"
}
```

The backend resolves the token, determines action and trip, checks the student's active transport assignment, and records check-in or check-out transactionally. A future API may require an idempotency key for mobile retry handling.

## Parent endpoints

| Method | Path | Access | Purpose |
| --- | --- | --- | --- |
| GET | /parent/me | PARENT | Parent profile and linked children |
| GET | /parent/children | PARENT | Linked child profiles and active assignments |
| GET | /parent/children/{studentId}/status | PARENT | Today's trip/attendance status |
| GET | /parent/children/{studentId}/attendance | PARENT | Child attendance history |
| GET | /parent/notifications | PARENT | Notification history |
| PATCH | /parent/notifications/{notificationId} | PARENT | Mark notification read |
| PATCH | /parent/notification-preferences | PARENT | Update supported notification preferences |

Every child path verifies a parent_student relationship before returning data. Knowing or guessing a student UUID is not authorization.

## Cross-role communication and incident endpoints

| Method | Path | Access | Purpose |
| --- | --- | --- | --- |
| GET | /announcements | Authenticated | Visible announcements for current account |
| POST | /incidents | STUDENT or PARENT | Report an incident about self/linked child |
| GET | /incidents/{incidentId} | Reporter, authorized linked parent, assigned driver/admin | Read report status |
| GET | /notifications | Authenticated | Current account's notification history |
| PATCH | /notifications/{notificationId}/read | Authenticated | Mark own notification read |

## Access matrix

| Resource/action | Admin | Driver | Student | Parent |
| --- | --- | --- | --- | --- |
| Manage buses/routes/users/allocations | Yes | No | No | No |
| View own assigned trip/roster | All trips | Assigned trips only | No | No |
| Issue trip QR | No | Assigned active trip | No | No |
| Check in/out | No | No | Own account only | No |
| View attendance history | All | Assigned trip roster | Own | Linked children only |
| Submit feedback | Manage campaigns/review | No | Own account | No |
| Publish announcements | Yes | No | No | No |
| Read announcements | Yes | Relevant items | Relevant items | Relevant items |
| Read notification history | Admin tools as authorized | Own | Own | Own |
| Manage incident | Yes | Assigned/report-related | Submit own | Submit for linked child |

## State transitions and responses

### Trip

SCHEDULED -> IN_PROGRESS -> COMPLETED  
SCHEDULED -> CANCELLED

Reject duplicate start, start by an unassigned driver, and end by a non-assigned driver. End-trip handling must define whether incomplete student records require a reason or an explicit authorized confirmation.

### Attendance

ABSENT/NO ROW -> CHECKED_IN -> CHECKED_OUT

The persisted row may represent state with timestamps:

- Check-in: create row with checked_in_at and pickup stop.
- Check-out: conditionally set checked_out_at and drop stop where checked_in_at is present and checked_out_at is null.
- Duplicate check-in, check-out before check-in, invalid stop, wrong trip, expired QR, and unassigned student return specific 4xx errors.

## API items to settle before implementation

- Parent login and multi-child account rule.
- Password reset verification and delivery channel.
- Whether attendance scan is one QR per action or action inferred from current attendance.
- Whether drivers select the stop manually, GPS selects it, or trips use a single boarding/drop-off QR.
- Exact endpoint behavior for CSV import errors and partial success.
- Export format and pagination limits.
- Incident categories, privacy rules, and file attachment requirements.
- Notification preference granularity and FCM device-token lifecycle.

