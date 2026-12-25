# Smart Commute: Development Roadmap

## Working approach

Develop in small, demonstrable milestones. Keep backend rules authoritative, build one role flow at a time, and test each business transition before connecting the next UI. Do not begin implementation until the user approves the plan and resolves decisions that affect the data model or authentication.

## Phase 0: Plan review and product decisions

- Review the five Stage A documents.
- Confirm parent account/multiple-child semantics.
- Confirm the QR stop/action flow and trip direction model.
- Confirm password recovery channel and initial credential provisioning.
- Decide whether incidents are in the first release.
- Confirm Android and Flutter Web as first targets.
- Add missing Figma screens and their empty, loading, success, and error states.

Exit condition: approved product rules and screen inventory.

## Phase 1: Environment and repository setup

- Verify or install Java 21, Maven, Flutter/Dart, PostgreSQL, Git, IDEs, Android tooling, and Postman.
- Decide whether backend and Flutter remain in this monorepo.
- Add root README, .gitignore files, environment configuration examples, and contribution/run instructions.
- Initialize backend and Flutter projects with a minimal health page only after approval.

Exit condition: backend and Flutter starter projects build locally with no secrets committed.

## Phase 2: PostgreSQL design and configuration

- Finalize logical ERD, account policy, constraints, and time-zone policy.
- Choose schema migration tooling (recommended: Flyway) and create initial migrations.
- Configure local PostgreSQL and separate development/test credentials.
- Add seed data for non-sensitive demo accounts only.
- Add indexes, unique constraints, and allocation/attendance conflict safeguards.

Exit condition: schema can be created from migrations and representative records satisfy constraints.

## Phase 3: Spring Boot foundation

- Create Maven Spring Boot application with Web, Security, Data JPA, Validation, PostgreSQL, and test dependencies.
- Configure profiles and externalized secrets.
- Establish feature packages, DTO conventions, exception responses, CORS policy, logging, and health endpoint.
- Add database connectivity and migration startup.

Exit condition: application starts and reports database readiness without exposing secrets.

## Phase 4: Domain and persistence layers

Implement entities and repositories in dependency order:

1. User and role profile records.
2. Buses, routes, and ordered stops.
3. Planned allocations and student transport history.
4. Trips and attendance.
5. Feedback campaigns, feedback, announcements, notifications, and incidents.

Then implement service-level rules and DTO boundaries.

Exit condition: core constraints and service behaviors are covered by focused tests.

## Phase 5: Authentication and authorization

- Implement username/password authentication using BCrypt.
- Add server-derived role authorities, short-lived access token, and selected refresh/revocation strategy.
- Implement first-login password change.
- Add approved password recovery channel and rate limits.
- Enforce driver ownership, student self-access, and parent-child relationship checks.
- Document local demo-account provisioning without committing reusable passwords.

Exit condition: each role can authenticate and cannot access another role's protected data.

## Phase 6: Admin APIs

Build administration in dependency order:

1. Bus and driver CRUD/deactivation.
2. Route and ordered stop CRUD.
3. Student import/profile and parent linking.
4. Student route and stop assignments.
5. Bus/route/driver allocation and conflict validation.
6. Trip scheduling and admin dashboard queries.

Exit condition: admin can create a complete route, fleet allocation, and student assignment with capacity and time conflict checks.

## Phase 7: Flutter foundation and design system

- Choose Riverpod (recommended) or Provider and record the decision.
- Build reusable typography, palette, buttons, inputs, cards, status labels, navigation, responsive shell, and API client.
- Build login, first-login password change, reset flow, loading/error states, and role-based routing.
- Match supplied exports and document any interpretation where PNGs are ambiguous.

Exit condition: authenticated role routing works against the backend and the shared visual system matches the reference.

## Phase 8: Admin web portal

Implement the exported admin screens in order:

1. Dashboard and responsive navigation.
2. Buses and drivers.
3. Routes and stops.
4. Students and parents.
5. Bus/driver allocations.
6. Trips and attendance.
7. Feedback campaigns and feedback inbox.
8. Announcements.
9. Reports and settings.

Add forms, filters, pagination, empty/loading/error states, and confirmation for destructive-looking actions.

Exit condition: admin can complete the main setup workflow and see backend-backed records.

## Phase 9: Driver app and trip management

- Implement driver profile, assigned trip list, trip detail, route progress, and student roster.
- Implement start/end trip and exception handling.
- Restrict driver operations to assigned trips.
- Refresh roster from server state.

Exit condition: an assigned driver can start and complete a scheduled trip; another driver cannot.

## Phase 10: Dynamic QR and attendance

- Implement backend token generation, hashing, expiry, revocation, and trip/stop/action binding.
- Implement driver QR display/refresh screen and student camera scanner.
- Implement permission, expired token, wrong trip, duplicate scan, offline, and success states.
- Implement transactional check-in/check-out and parent notification event creation.
- Add concurrency and replay tests.

Exit condition: a valid assigned student can board and check out once on the correct trip; invalid scans cannot change attendance.

## Phase 11: Student app

- Implement student home (after design decision), My Bus, QR scanning, attendance history, announcements, and feedback.
- Restrict all profile/history data to the authenticated student.
- Use server time and current trip state for status display.

Exit condition: a student sees only their own assignment/history and can complete their attendance workflow.

## Phase 12: Parent app

- Implement child selector, overview, attendance history, notification inbox, and preferences.
- Enforce parent-child linkage on every API call.
- Add clear states for no linked child and multiple linked children.

Exit condition: a parent sees only linked children and their attendance/notifications.

## Phase 13: Firebase Cloud Messaging

- Configure Firebase project and platform credentials outside source control.
- Register and revoke device tokens.
- Persist notification records before sending.
- Add retry/backoff and delivery status.
- Test boarding, drop-off, delay, assignment, and announcement messages.

Exit condition: notifications appear in-app and FCM failures do not lose the business event.

## Phase 14: Feedback, announcements, and incidents

- Implement campaign targeting and active windows.
- Implement feedback submission, moderation/resolution, and announcements by role/route/recipient.
- Implement incident reporting and triage if included in the approved release.
- Validate all audience scopes server-side.

Exit condition: target users see only relevant content and invalid/inactive submissions are rejected.

## Phase 15: Integration and acceptance testing

- Verify API contracts between Flutter and Spring Boot.
- Add repository/service/security tests and Flutter unit/widget tests.
- Run end-to-end role journeys: admin setup, driver trip, student boarding/drop-off, parent notification/history.
- Verify allocation conflicts, capacity limits, token expiry, duplicate scans, and access control.
- Test Android permission and network failure paths.

Exit condition: agreed acceptance scenarios pass and defects are triaged before release.

## Phase 16: Docker and deployment

- Containerize backend and local PostgreSQL for repeatable development.
- Select AWS runtime and managed PostgreSQL options after estimating cost and operational needs.
- Configure TLS, secrets, database backups, migrations, logs, health checks, monitoring, and rollback.
- Build Flutter Web and Android release artifacts.
- Prepare a deployment and recovery runbook.

Exit condition: a staging deployment is verified, secrets are externalized, and restore/rollback steps are documented.

## Dependency map

```mermaid
flowchart TD
    P[Plan approval and open decisions] --> DB[Database migrations]
    P --> UI[Design system and Flutter shell]
    DB --> BE[Spring Boot domain and APIs]
    BE --> AUTH[Authentication and authorization]
    AUTH --> ADMIN[Admin setup workflows]
    ADMIN --> DRIVER[Driver trips]
    DRIVER --> QR[QR attendance]
    QR --> STUDENT[Student app]
    QR --> PARENT[Parent app]
    QR --> FCM[Notifications]
    ADMIN --> COMM[Feedback and announcements]
    STUDENT --> TEST[Integration and acceptance]
    PARENT --> TEST
    FCM --> TEST
    COMM --> TEST
    TEST --> DEPLOY[Docker and deployment]
```

## Teaching and delivery checklist per implementation task

For each approved coding task, explain:

1. What is being built and why.
2. Which files are created or changed.
3. The role of important classes and Flutter widgets.
4. The relevant Java/Flutter concepts in context.
5. How the UI calls the API and what data comes back.
6. Exact run/test commands and expected results.
7. Common errors and how to diagnose them.

Update the project README and implementation checklist as milestones complete. Do not claim a feature works until it has been verified.

