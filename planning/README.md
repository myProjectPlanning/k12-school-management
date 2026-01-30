# K-12 School Management Platform - Planning Hierarchy

This directory contains the extracted Epic → Story → Task planning hierarchy from the project documentation.

## Structure

```
planning/
├── epics/                    # 5 Epics (value-driven capabilities)
│   ├── epic-01-school-communication.md
│   ├── epic-02-notification-system.md
│   ├── epic-03-student-administration.md
│   ├── epic-04-user-identity-management.md
│   └── epic-05-school-administration.md
├── stories/                   # 10 Stories (independently releasable)
│   ├── epic-01/
│   │   ├── story-01-direct-messaging.md
│   │   ├── story-02-class-announcements.md
│   │   └── story-03-school-wide-announcements.md
│   ├── epic-02/
│   │   ├── story-01-mobile-push-notifications.md
│   │   └── story-02-notification-preferences.md
│   ├── epic-03/
│   │   ├── story-01-student-records-management.md
│   │   └── story-02-daily-attendance.md
│   ├── epic-04/
│   │   ├── story-01-authentication-authorization.md
│   │   └── story-02-user-lifecycle-management.md
│   └── epic-05/
│       └── story-01-school-tenant-management.md
├── tasks/                     # 58 Tasks (comprehensive coverage)
│   ├── epic-01/
│   │   ├── story-01/ (7 tasks: backend x3, database x1, frontend x1, mobile x2)
│   │   ├── story-02/ (6 tasks: backend x2, database x1, frontend x1, mobile x2)
│   │   └── story-03/ (5 tasks: backend x2, frontend x1, mobile x2)
│   ├── epic-02/
│   │   ├── story-01/ (5 tasks: backend x4, database x1)
│   │   └── story-02/ (4 tasks: backend x3, frontend x1)
│   ├── epic-03/
│   │   ├── story-01/ (2 tasks: backend x1, database x1)
│   │   └── story-02/ (8 tasks: backend x2, database x1, frontend x1, mobile x4)
│   ├── epic-04/
│   │   ├── story-01/ (3 tasks: backend x2, database x1)
│   │   └── story-02/ (5 tasks: backend x3, database x1, frontend x1)
│   └── epic-05/
│       └── story-01/ (4 tasks: backend x2, database x1, infra x1)
└── _meta/                     # Metadata and analysis
    ├── run-log.md             # Extraction execution summary
    ├── dependency-map.md      # Epic/Story/Task dependencies
    ├── capability-map.md      # Discovered capabilities mapping
    └── source-index.md        # Documentation coverage analysis
```

## Summary Statistics

- **Epics**: 5 (value-driven capabilities)
- **Stories**: 10 (independently releasable units)
- **Tasks**: 58 (comprehensive coverage, single-domain atomic tasks)
- **Source Documents**: 81 files (Markdown, YAML, Gherkin)
- **Technical Domains**: backend (52%), database (17%), frontend (12%), mobile-android (10%), mobile-ios (9%), infra (2%)

## Quick Reference

### Epics Overview

| Epic | Value | Primary Capability | Stories |
|------|-------|-------------------|---------|
| **01. School Communication** | Real-time teacher-parent communication | Multi-channel messaging infrastructure | 3 |
| **02. Notification System** | Real-time notifications with preference control | Multi-channel notification delivery | 2 |
| **03. Student Administration** | Digital student records and attendance | Student information management | 2 |
| **04. User & Identity Management** | Secure authentication and authorization | User identity infrastructure | 2 |
| **05. School Administration** | Multitenant SaaS platform | Tenant management infrastructure | 1 |

### Critical Path

1. **Epic 05** (School Admin) → Foundation for multitenancy
2. **Epic 04** (User/Identity) → Authentication for all features
3. **Epic 01** (Communication) + **Epic 03** (Student Admin) → Can develop in parallel
4. **Epic 02** (Notifications) → Supports both Epic 01 and 03

### Task Domain Distribution

- **Backend** (30 tasks): API endpoints, domain logic, event publishing/consuming, JWT auth, scheduling, reporting, email templates
- **Database** (10 tasks): PostgreSQL schemas, Flyway migrations, indexes
- **Frontend** (7 tasks): React components, TanStack Query integration, state management
- **Mobile Android** (6 tasks): Kotlin, Jetpack Compose, teacher and parent views
- **Mobile iOS** (5 tasks): Swift, SwiftUI, teacher and parent views
- **Infrastructure** (1 task): nginx API Gateway, tenant routing

## Usage

### For Developers
Each Task includes:
- **Tech Domain**: Backend, frontend, mobile, database, or infra
- **Input**: Required documentation, specs, and existing code
- **Output**: Concrete deliverable (API endpoint, component, migration, etc.)
- **Validation**: Acceptance criteria and tests
- **Sources**: Links to relevant documentation

### For Product Owners
Each Epic includes:
- **Value**: Business problem solved and who benefits
- **Primary Capability**: Reusable capability established
- **Success Metric**: Measurable outcomes
- **Exit Criteria**: Concrete completion conditions

Each Story includes:
- **Outcome**: What users can do after release
- **Scope**: What's included/excluded
- **Test Reference**: Gherkin scenarios validating behavior
- **Release Condition**: Checklist for release readiness

### For Project Managers
See `_meta/dependency-map.md` for:
- Epic dependencies and critical path
- Story sequencing recommendations
- Parallel development opportunities

See `_meta/capability-map.md` for:
- All discovered capabilities
- Epic → capability mapping
- Cross-cutting concerns

## Traceability

All planning artifacts include **Sources** sections referencing:
- Feature documentation (`/ref/docs/features/`)
- Gherkin scenarios (`/ref/shared/gherkin-features/`)
- API contracts (`/ref/shared/api-contracts/`)
- Architecture docs (`/ref/docs/architecture/`)
- Design docs (`/ref/docs/plans/`)

This ensures every Epic, Story, and Task is traceable to original requirements and design decisions.

## Notes

- This is a **comprehensive** set of Tasks covering all Stories with complete technical domain breakdown
- Created using the **universal-planning-extractor** skill
- Follows value-driven planning principles (not task-based breakdown)
- All artifacts are **deterministically generated** from documentation
- IDs follow sequential pattern: `epic-XX`, `story-XX`, `task-XX`
- **Updated 2025-01-30**: Expanded from 35 to 58 tasks for complete Story coverage

## Next Steps

1. **Review Epics** with stakeholders to validate value statements
2. **Prioritize Stories** based on business needs and dependencies
3. **Expand Tasks** for Stories requiring more granular breakdown
4. **Assign Tasks** to development teams based on technical domains
5. **Track Progress** using Task IDs (epic-XX/story-YY/task-ZZ format)

## Related Documentation

- **System Architecture**: `/ref/docs/architecture/system-overview.md`
- **Design Document**: `/ref/docs/plans/2025-01-30-k12-school-management-design.md`
- **Feature Index**: `/ref/docs/features/README.md`
- **API Contracts**: `/ref/shared/api-contracts/README.md`
- **Project README**: `/ref/README.md`
