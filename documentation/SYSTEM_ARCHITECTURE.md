# Smart Commute: System Architecture

## Architecture goals

- Keep transportation business rules in Spring Boot, not in Flutter or Firebase.
- Use PostgreSQL as the source of truth for accounts, assignments, trips, attendance, feedback, announcements, and notification history.
- Use one Flutter codebase for mobile users and the responsive admin web portal.
- Enforce role and relationship permissions at the backend.
- Keep external services, especially FCM and future maps, behind backend integrations.

## Proposed system

This is a modular monolith: one Spring Boot service organized by business feature and layers. It is a simpler first deployment than distributed services and still keeps modules understandable and testable.

```mermaid
flowchart LR
    A[Admin web: Flutter Web] -->|HTTPS JSON REST| API
    M[Driver / Student / Parent: Flutter mobile] -->|HTTPS JSON REST| API
    API[Spring Boot API<br/>Java 21] --> SEC[Spring Security + JWT]
    API --> MOD[Feature modules<br/>auth, users, fleet, routes,<br/>trips, attendance, messaging]
    MOD --> JPA[Spring Data JPA / Hibernate]
    JPA --> DB[(PostgreSQL)]
    MOD --> FCM[Firebase Cloud Messaging]
    FCM --> M
    API -. future location APIs .-> MAP[Maps provider]
```

Clients never connect directly to PostgreSQL. FCM transports push messages but does not own application records.

## Technology choices

| Technology | What it is | Why it is used | Communication and boundary |
| --- | --- | --- | --- |
| Flutter and Dart | Cross-platform UI toolkit and language | One maintainable client for mobile roles and the admin web portal | Screens call typed client services that send HTTPS JSON requests |
| Flutter Web | Flutter compiled for browser use | Reuses the design system and API client for the admin portal | Browser talks only to the Spring Boot API; layouts adapt to screen size |
| Riverpod (recommended) | Flutter state-management and dependency injection library | Gives screens testable, explicit access to authentication, API services, and feature state | Providers expose repositories/services; it is not a backend or database |
| Java 21 | Backend language/runtime | Strong typing and a good fit for Spring development and learning | Runs the Spring Boot service |
| Spring Boot / Spring Web | Java application framework and REST stack | Provides application startup, HTTP endpoints, configuration, and dependency wiring | Controllers receive requests and call services |
| Spring Security | Authentication and authorization framework | Verifies credentials and protects role-specific operations | A JWT filter authenticates requests before controller execution |
| JWT | Signed bearer-token format | Carries authenticated identity and role between requests | Flutter sends an access token in the Authorization header; backend verifies its signature and expiry |
| Spring Data JPA / Hibernate | Repository abstraction and ORM | Maps domain entities to PostgreSQL and supports transactions | Repositories are called from services; Hibernate issues SQL |
| PostgreSQL | Relational database | Enforces durable relationships, uniqueness, and attendance integrity | Accessible only from the backend |
| Bean Validation | Request validation framework | Rejects malformed input at API boundaries | DTO constraints run before service logic; database constraints remain the final safeguard |
| Firebase Cloud Messaging | Push delivery service | Delivers mobile notifications when a device is not actively using the app | Backend submits messages; PostgreSQL retains notification records and delivery state |
| QR library | QR image generation and camera scanning packages | Displays server-issued trip tokens and reads them on student devices | QR contains an opaque short-lived token; only the backend decides whether it is valid |
| Maven | Java build and dependency tool | Reproducible backend builds and dependency management | Builds and runs the Spring Boot application |
| JUnit 5 and Mockito | Java test tools | Verify business rules and service behavior | Used during implementation and the test phase |
| Docker | Container packaging | Reproducible deployment for backend and PostgreSQL in development/hosting | Containers are introduced after local integration is stable |
| Google Maps provider | Map and location service | Future route visualization and GPS tracking | Not required for the core attendance release; exact provider/API plan remains open |

Riverpod is the recommended choice over Provider because the app needs shared authentication, typed feature repositories, asynchronous request state, and isolated tests across four roles. Confirm the choice when frontend setup begins. Avoid placing business rules in state providers; keep those in backend services.

## Backend module and layer structure

Organize code by feature, with controller/service/repository boundaries inside each feature:

- auth: sign-in, token refresh, password change/reset.
- users: user identity and role-specific profile lookup.
- fleet: buses, drivers, routes, stops, allocations, student transport assignments.
- trips: scheduling, start/end, active assignment validation.
- attendance: QR issuance/validation and check-in/check-out.
- communications: announcements, feedback, notification history, FCM delivery.
- incidents: transport issue reporting and resolution.
- reports: read-only operational summaries.

Each feature follows:

1. Controller: HTTP mapping, authorization annotations, DTO input/output.
2. Service: business rules and transaction boundaries.
3. Repository: persistence queries.
4. Entity: database mapping, not returned directly to clients.
5. DTO: API contract.
6. Exception mapping: consistent safe error responses.

## Authentication flow

```mermaid
sequenceDiagram
    actor User
    participant App as Flutter
    participant API as Spring Boot
    participant DB as PostgreSQL
    User->>App: Submit username and password
    App->>API: POST /api/v1/auth/login
    API->>DB: Find enabled account by username
    DB-->>API: User, password hash, stored role
    API->>API: Verify BCrypt password
    API-->>App: Access token, refresh token, role summary
    App->>App: Route to role dashboard from server response
    App->>API: Protected request with bearer access token
    API->>API: Verify signature, expiry, user status, authorities
    API-->>App: Authorized resource or 401/403
```

The client may use the returned role to choose a dashboard, but authorization always uses the server-verified account. Student and parent profile endpoints derive the account identity from the token; callers cannot request another user's data by changing an ID.

JWT access tokens should be short-lived. If refresh tokens are used, store only a hash or use a revocable session record, rotate tokens on refresh, and revoke them on logout/password reset. Never log credentials or raw tokens.

## QR attendance flow

```mermaid
sequenceDiagram
    actor Driver
    participant DriverApp as Driver Flutter
    participant API as Spring Boot
    participant DB as PostgreSQL
    actor Student
    participant StudentApp as Student Flutter
    Driver->>DriverApp: Start assigned trip and select current stop/action
    DriverApp->>API: Start trip / request QR
    API->>DB: Validate assignment; create trip and QR-token hash
    API-->>DriverApp: Trip state and opaque QR payload
    DriverApp-->>StudentApp: Display QR for scan
    Student->>StudentApp: Authenticate and scan
    StudentApp->>API: Submit QR payload
    API->>DB: Validate token, trip, stop, assignment, expiry, attendance state
    API->>DB: Insert/update attendance in one transaction
    API-->>StudentApp: Boarding or drop-off result
    API-->>DriverApp: Updated roster on refresh/poll
    API->>DB: Persist parent notification
    API->>FCM: Deliver push asynchronously
```

QR properties and attendance rules:

- The QR payload is an unguessable random value; persist its hash, not the raw token.
- The token is tied to one active trip and one action/stop context and expires quickly.
- A QR may be scanned by many assigned students while it is displayed. It is not globally single-use.
- A given student can perform each valid attendance transition only once for the trip. Duplicate/replayed scans return a safe idempotent result or a conflict.
- Boarding creates the attendance row. Drop-off requires an existing boarded row without a drop-off timestamp.
- The backend derives student identity from the authenticated account and verifies that the student is assigned to the trip's route/bus.
- Trip start/end and attendance changes use database transactions.

## Notification flow

1. A business event such as boarding, drop-off, delay, or allocation change commits to PostgreSQL.
2. The backend creates a notification record for each authorized recipient.
3. An asynchronous delivery worker sends FCM messages and updates delivery status/retry count.
4. A parent can still see the notification in-app even if push delivery fails.

Do not call FCM inside the critical attendance transaction. The first implementation may use a persisted notification queue/status in PostgreSQL; an external queue can be considered only if scale requires it.

## Data and trust boundaries

- Flutter is an untrusted client. Validate every request server-side.
- PostgreSQL constraints protect uniqueness and referential integrity even when application validation has a bug.
- FCM is an external delivery channel, not an authorization system.
- Maps are outside the first-release critical path.
- Use TLS in deployed environments and environment-managed secrets. Keep database credentials, JWT signing keys, and Firebase service credentials out of source control.
- Store timestamps in UTC using timezone-aware database types; display them in Asia/Kolkata for the supplied project context.
- Expose DTOs rather than JPA entities to prevent accidental data leakage and serialization cycles.

## Deployment shape

For local development, run Spring Boot and PostgreSQL locally or in Docker and point Flutter at the local API. For deployment, package the backend as a container, use a managed PostgreSQL instance, serve Flutter Web from a static host, and distribute the mobile app through the chosen Android channel. Keep environment-specific configuration separate.

Production hosting, AWS service selection, domain, TLS, backups, monitoring, and Firebase project ownership remain deployment decisions for a later phase.

