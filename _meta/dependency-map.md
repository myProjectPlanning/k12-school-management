# Dependency Map

## Epic Dependencies

```mermaid
graph TD
    Epic05[Epic 05: School Administration] --> Epic04[Epic 04: User & Identity Management]
    Epic04 --> Epic01[Epic 01: School Communication]
    Epic04 --> Epic03[Epic 03: Student Administration]
    Epic01 --> Epic02[Epic 02: Notification System]
    Epic03 --> Epic02
```

### Dependency Details

| Epic | Depends On | Blocks |
|------|------------|--------|
| **Epic 05: School Administration** | None (foundational) | Epic 04 (tenant context required for users) |
| **Epic 04: User & Identity Management** | Epic 05 | Epic 01, Epic 03 (auth required for features) |
| **Epic 01: School Communication** | Epic 04, Epic 05 | Epic 02 (messaging triggers notifications) |
| **Epic 03: Student Administration** | Epic 04, Epic 05 | Epic 02 (attendance triggers notifications) |
| **Epic 02: Notification System** | Epic 01, Epic 03, Epic 04 | None (supports other epics) |

## Critical Path

The minimum sequence of Epics that must be delivered in order:

1. **Epic 05: School Administration** (Foundation)
   - Establishes multitenancy infrastructure
   - Enables tenant-scoped data for all other features

2. **Epic 04: User & Identity Management** (Foundation)
   - Provides authentication for all users
   - Enables role-based access control

3. **Epic 01: School Communication** OR **Epic 03: Student Administration** (Parallel)
   - Can be developed in parallel after Epic 04
   - Both enable Epic 02

4. **Epic 02: Notification System** (Support)
   - Depends on event publishers from Epic 01 and Epic 03
   - Provides real-time notifications to users

## Story Dependencies

### Epic 01: School Communication
- Story 01 (Direct Messaging) → Independent
- Story 02 (Class Announcements) → Independent
- Story 03 (School Announcements) → Independent

### Epic 02: Notification System
- Story 01 (Mobile Push) → Story 02 (Preferences use push infrastructure)
- Story 02 (Preferences) → Enhances Story 01

### Epic 03: Student Administration
- Story 01 (Student Records) → Story 02 (Attendance requires students to exist)

### Epic 04: User & Identity Management
- Story 01 (Auth/Z) → Story 02 (User Lifecycle requires auth)
- Story 02 (User Lifecycle) → Independent

### Epic 05: School Administration
- Story 01 (Tenant Management) → Foundation for all

## Task Dependencies (Sample)

### Epic 01 Story 01: Direct Messaging
1. Database: Task 04 (Schema) → Backend: Task 01 (API depends on schema)
2. Backend: Task 01 (API) → Frontend: Task 05 (UI depends on API)
3. Backend: Task 02 (Domain) → Backend: Task 03 (Events depend on domain)
4. Backend: Task 03 (Events) → Epic 02 Story 01 Task 03 (Consumers process events)

### Epic 04 Story 01: Authentication
1. Database: Task 03 (Schema) → Backend: Task 01 (API depends on users table)
2. Backend: Task 01 (API) → Backend: Task 02 (JWT validates login)
3. Backend: Task 02 (JWT) → All other API endpoints (require JWT validation)

### Epic 05 Story 01: Tenant Management
1. Database: Task 03 (Schema) → Backend: Task 01 (API depends on schools table)
2. Backend: Task 01 (API) → Infra: Task 04 (API Gateway routes to services)
3. Backend: Task 02 (Tenant Filter) → All services (require tenant isolation)
