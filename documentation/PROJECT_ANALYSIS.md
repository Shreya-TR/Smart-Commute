# Smart Commute: Project Analysis

## Purpose and scope

Smart Commute is a college transportation management system for administrators, drivers, students, and parents. This document records the current project state, the available UI references, the proposed user workflows, and the decisions that need to be settled before implementation.

The supplied project instructions explicitly ask for analysis first and application implementation only after approval. The work in this stage is limited to project documentation.

## Workspace inspection

The workspace currently contains:

- The Design directory with 29 exported PNG screens.
- Empty smart-commute-backend and smart-commute-flutter directories.
- An empty or not-yet-populated documentation directory.

There are no Java or Dart source files, build manifests, SQL files, README, Figma source file, or existing project documents in the workspace. The supplied design material is PNG export only, so it shows appearance but not interactive behavior, component definitions, or Figma prototype links.

## Design inventory

### Design system and authentication

| Export | What it shows |
| --- | --- |
| Smart Commute · Design System | Navy and blue palette, typography, controls, status styles, and mobile navigation examples |
| Splash Screen | Brand loading state |
| Welcome Screen | Public introduction and sign-in entry point |
| Login | Username or email and password |
| Forgot Password | Credential recovery request |
| Reset Password | New password form |
| First-Login Password Change | Required initial password update |

### Admin web portal

| Export | Main purpose |
| --- | --- |
| Admin Dashboard | Fleet summary, fleet distribution, boarding snapshot, active trips |
| Admin Bus Management | Bus inventory, capacity, route/driver assignments, bus status |
| Admin Route Management | Routes, route summary, map illustration, ordered stops |
| Admin Student Management | Student records, transport assignment, pickup/drop points, linked parent |
| Admin Driver Management | Driver roster, availability, assigned bus, performance summary |
| Admin Bus & Driver Allocation | Route/shift allocation overview |
| Admin Attendance Management | Current trip boarding ledger and attendance export |
| Admin Trip Management | Scheduled and active trips |
| Admin Feedback Management | Feedback queue, category, route, resolution status |
| Admin Announcements | Announcement history, audience, urgency, publication status |
| Admin Reports & Analytics | Fleet use and route attendance summaries |
| Admin Settings | Portal preferences, notification settings, account/session controls |

### Driver mobile app

| Export | Main purpose |
| --- | --- |
| Driver My Trip | Active trip, route progress, stop sequence, recent trips |
| Driver Student Monitoring | Student roster and boarded/not-boarded filters |
| Driver Profile | Assigned duty, driver profile, support and sign-out |

### Student mobile app

| Export | Main purpose |
| --- | --- |
| Student My Bus | Assigned bus, driver, pickup/drop stops, route stop sequence |
| Student Attendance History | Calendar and daily trip history |
| Student Announcements | Delay, feedback, holiday, and driver update notices |
| Student Feedback | Active campaign, rating, category, comments, past campaigns |

### Parent mobile app

| Export | Main purpose |
| --- | --- |
| Parent Attendance History | Child selector, monthly summary, morning/evening trip records |
| Parent Notifications | Boarding, delay, drop-off, driver update, and holiday notices |
| Parent Profile | Linked child, notification preferences, support, sign-out |

## Visual design observations

The design system specifies:

- Navy #142B4A, blue #2878D0, background #F4F7FB, white cards, green success #137A47, amber warning #A85A08, and red error #BA1A1A.
- Poppins for headings and Inter for body text and labels.
- 28/38 page titles, 22/30 section titles, 14/21 body copy, and 12/18 metadata.
- Controls with a 44 px minimum height and an 8 px radius.
- A spacing scale of 4, 8, 12, 16, 24, 32, and 48 px.
- Text labels paired with status colors, which is important for accessibility.

The admin screens are wide web layouts with a persistent left navigation and a compact header. Mobile screens use bottom navigation. One Flutter codebase can support Android/iOS-style mobile layouts and Flutter Web, with responsive navigation and layouts for the admin portal.

## User roles and core workflows

### Admin

The admin manages master data and operations:

1. Create or update buses, routes, ordered route stops, drivers, students, and parent links.
2. Allocate a bus, route, driver, shift, and effective time window.
3. Assign students to a route and pickup/drop stops, checking route compatibility and seat capacity.
4. Schedule and monitor trips.
5. Review attendance, feedback, announcements, and reports.
6. Resolve incidents and exceptions.

### Driver

1. Sign in and view the currently valid assignment and trip.
2. Start an assigned trip.
3. Display a short-lived QR code for the active trip and stop/action.
4. Monitor student boarding and drop-off status.
5. End the trip and resolve or record outstanding attendance exceptions.

The driver screenshots show trip progress and a student roster, but do not show a QR display screen or a clear driver home/schedule screen.

### Student

1. Sign in with the student username.
2. View the assigned bus, driver, route, pickup stop, and drop stop.
3. Scan a driver QR code to board.
4. Scan the appropriate QR code at drop-off.
5. Review attendance history, announcements, and open feedback campaigns.

The student screenshots show bus details, attendance, announcements, and feedback. They do not show a student home screen, camera/QR scanning flow, or scan success/error state.

### Parent

1. Sign in with the parent account.
2. Select a linked child if more than one is linked.
3. View assignment and trip status.
4. Receive boarding, drop-off, delay, and assignment notifications.
5. Review trip history and manage notification preferences.

The parent screenshots show profile, notifications, and attendance history. They do not show a parent home/child overview screen.

## Username and account rules recorded in the supplied notes

- Student usernames are 4MH23IS001 through 4MH23IS120.
- The parent username convention appends P to the corresponding student username, for example 4MH23IS001P.
- Driver usernames use DRV001-style identifiers.
- The admin username example is ADMIN001.
- The backend determines the role from the stored account; the client does not submit a trusted role.
- Passwords are stored as BCrypt hashes, and first-use passwords must be changed.

Student username validation should check the complete permitted range, including zero-padded values, and confirm the student record exists when creating a parent link.

## Recommended first release boundary

### Core release

- Authentication and role-based access.
- Bus, route, stop, driver, student, parent, and allocation administration.
- Trip schedule and trip lifecycle.
- Dynamic QR attendance with check-in/check-out state validation.
- Student and parent history.
- Announcements and feedback campaigns.
- Persistent notification history and FCM delivery.
- Basic administrative reports.

### Later enhancement

- Live GPS tracking and map-based ETA.
- Automatic route and seat optimization.
- Advanced transport analytics.
- Rich incident workflows if not needed for the first operational release.

The welcome screen advertises live GPS tracking, while the project notes place Google Maps tracking after core QR attendance. Treat live tracking as a later phase unless the user explicitly promotes it into the first release.

## Gaps and decisions to settle

| Topic | Current evidence | Planning conclusion |
| --- | --- | --- |
| Parent with multiple children | Parent usernames are derived from a student, while the product notes also request multiple children per parent account | Keep a many-to-many parent/student relationship in the data model, but decide whether one parent login can link siblings, or whether each child has a separate parent login |
| Trip and QR screens | Driver My Trip exists, but QR display and student scanner screens do not | Add driver QR display, student scanner, permission denial, success, expired token, wrong trip, and duplicate scan designs |
| Student home | No student dashboard export | Define the home screen content and navigation entry state |
| Parent home | No parent overview export | Define selected-child summary, current status, and today’s trip card |
| Trip direction and stop semantics | Morning/evening examples exist; scan may happen at pickup and drop | Confirm trips are direction-specific and whether the driver activates a new QR at each stop |
| Password recovery | Forgot/reset screens exist, but no delivery channel or identity verification is specified | Decide whether recovery uses verified email, phone, or an administrator-assisted process |
| Account provisioning | CSV import and first-login password change are requested; credential delivery is not defined | Define who creates accounts and how temporary credentials are delivered safely |
| Route map and GPS | Route screenshot has a map illustration; live tracking is described as future work | Treat the map as route visualization only in the first release; do not imply live location without GPS support |
| Admin/driver role allocation | Allocation screenshot shows routes, vehicles, and drivers | Define assignment effective dates, shifts, time overlap handling, and reassignment rules |
| Platform targets | Notes say Flutter mobile for driver/student/parent and Flutter Web for admin | Confirm first release device targets; the plan assumes Android mobile plus responsive web initially |
| Emergency and incident handling | Mentioned in requirements, not represented by a dedicated screen | Add incident reporting/triage screens or explicitly defer the module |

These are product decisions, not implementation blockers for documenting the architecture. They should be confirmed before the affected workflows are coded.

## Main technical risks

1. **Attendance integrity:** concurrent scans, stale QR codes, and invalid state transitions can create incorrect records. Attendance writes must be transactional and constrained by unique keys.
2. **Allocation conflicts:** the same driver or bus must not be assigned to overlapping service windows. Validate this in the service and reinforce it with a database constraint/locking strategy.
3. **Parent authorization:** a parent must only access linked children; checking only the PARENT role is insufficient.
4. **Credential bootstrap:** fixed initial passwords or unsafe credential distribution would undermine account security.
5. **Notification delivery:** FCM delivery is external and can fail after attendance is committed. Store notification history and retry delivery separately from the attendance transaction.
6. **Design completeness:** PNGs do not specify loading, empty, error, offline, responsive, or interaction states.
7. **Privacy:** student location and attendance history need role-scoped access and a defined retention policy.

## Stage A completion checklist

- [x] Workspace and design assets inventoried.
- [x] Four-role workflows described.
- [x] Architecture and technology choices documented.
- [x] Database entities and constraints planned.
- [x] API surface and authorization rules proposed.
- [x] Missing screens and unresolved decisions identified.
- [x] Development roadmap prepared.
- [ ] User reviews and approves the plan before application implementation.

