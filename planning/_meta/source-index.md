# Source Index

## Documentation Files

### Architecture Documentation (8 files)
| File | Used For |
|------|----------|
| `/ref/docs/architecture/system-overview.md` | Service layer, tech stack, multitenancy overview |
| `/ref/docs/architecture/microservices.md` | Service boundaries, hexagonal architecture |
| `/ref/docs/architecture/multitenancy.md` | Tenant isolation, data isolation |
| `/ref/docs/architecture/event-driven-architecture.md` | RabbitMQ events, integration patterns |
| `/ref/docs/architecture/api-gateway.md` | nginx routing, subdomain tenant resolution |
| `/ref/docs/architecture/data-flow.md` | Data flow between services |
| `/ref/docs/architecture/scaling-strategy.md` | Scalability considerations |
| `/ref/docs/architecture/disaster-recovery.md` | Backup and recovery |

### Feature Documentation (18 files)
| File | Used For |
|------|----------|
| `/ref/docs/features/README.md` | Feature categorization, phase roadmap |
| `/ref/docs/features/communications/direct_messaging.md` | Epic 01 Story 01 (messaging requirements, business rules) |
| `/ref/docs/features/communications/class_announcements.md` | Epic 01 Story 02 (announcements, scheduling, priority) |
| `/ref/docs/features/communications/school_announcements.md` | Epic 01 Story 03 (school-wide announcements) |
| `/ref/docs/features/admin/user_management.md` | Epic 04 Stories 01-02 (auth, user lifecycle) |
| `/ref/docs/features/admin/student_attendance.md` | Epic 03 Story 02 (attendance tracking, reports) |
| `/ref/docs/features/admin/student_records.md` | Epic 03 Story 01 (student profiles, parent linking) |
| `/ref/docs/features/admin/class_management.md` | Epic 03 Story 01 (class creation, teacher assignment) |
| `/ref/docs/features/notifications/push_notifications.md` | Epic 02 Story 01 (FCM/APNs, quiet hours, consolidation) |
| `/ref/docs/features/notifications/email_notifications.md` | Epic 02 Story 02 (email digests) |
| `/ref/docs/features/notifications/notification_preferences.md` | Epic 02 Story 02 (user preferences) |
| `/ref/docs/features/financial/payment-processing.md` | Future Phase 2 (not extracted) |
| `/ref/docs/features/financial/tuition-management.md` | Future Phase 2 (not extracted) |
| `/ref/docs/features/financial/financial-reports.md` | Future Phase 2 (not extracted) |
| `/ref/docs/features/financial/payment-portal.md` | Future Phase 2 (not extracted) |
| `/ref/docs/features/academic/gradebook.md` | Future Phase 3 (not extracted) |
| `/ref/docs/features/academic/assessments.md` | Future Phase 3 (not extracted) |
| `/ref/docs/features/academic/progress-reports.md` | Future Phase 3 (not extracted) |

### Design Documentation (5 files)
| File | Used For |
|------|----------|
| `/ref/docs/plans/2025-01-30-k12-school-management-design.md` | Overall design, database schemas, API routing, event flow |
| `/ref/docs/plans/phase-2-financial-design.md` | Future Phase 2 (not extracted) |
| `/ref/docs/plans/phase-3-academic-design.md` | Future Phase 3 (not extracted) |
| `/ref/docs/plans/infrastructure-improvements.md` | Infrastructure considerations |
| `/ref/docs/plans/performance-optimization.md` | Performance targets |

### API Documentation (6 files)
| File | Used For |
|------|----------|
| `/ref/docs/api/rest-apis.md` | API standards, REST conventions |
| `/ref/docs/api/authentication.md` | JWT auth flow, token structure |
| `/ref/docs/api/websocket-apis.md` | WebSocket connections (future) |
| `/ref/docs/api/error-handling.md` | RFC 7807 error responses |
| `/ref/docs/api/rate-limiting.md` | Rate limiting strategy |
| `/ref/shared/api-contracts/README.md` | OpenAPI spec index |

### API Contracts (5 files)
| File | Used For |
|------|----------|
| `/ref/shared/api-contracts/identity-service.yaml` | Epic 04 Tasks (auth endpoints, user management) |
| `/ref/shared/api-contracts/school-service.yaml` | Epic 05 Tasks (school registration, config) |
| `/ref/shared/api-contracts/communication-service.yaml` | Epic 01 Tasks (messaging, announcements) |
| `/ref/shared/api-contracts/notification-service.yaml` | Epic 02 Tasks (notifications, preferences) |
| `/ref/shared/api-contracts/admin-service.yaml` | Epic 03 Tasks (students, attendance) |

### Gherkin Scenarios (11 files)
| File | Used For |
|------|----------|
| `/ref/shared/gherkin-features/communications/send_direct_message.feature` | Epic 01 Story 01 Tasks (message scenarios, validation) |
| `/ref/shared/gherkin-features/communications/class_announcements.feature` | Epic 01 Story 02 Tasks (announcement scenarios) |
| `/ref/shared/gherkin-features/communications/announcement_management.feature` | Epic 01 Story 03 Tasks (school announcement scenarios) |
| `/ref/shared/gherkin-features/admin/user_management.feature` | Epic 04 Stories 01-02 Tasks (auth, user lifecycle) |
| `/ref/shared/gherkin-features/admin/student_attendance.feature` | Epic 03 Story 02 Tasks (attendance scenarios) |
| `/ref/shared/gherkin-features/academic/create_assessment.feature` | Future Phase 3 (not extracted) |
| `/ref/shared/gherkin-features/academic/generate_progress_report.feature` | Future Phase 3 (not extracted) |
| `/ref/shared/gherkin-features/academic/record_grade.feature` | Future Phase 3 (not extracted) |
| `/ref/shared/gherkin-features/financial/process_payment.feature` | Future Phase 2 (not extracted) |
| `/ref/shared/gherkin-features/financial/create_tuition_fee.feature` | Future Phase 2 (not extracted) |
| `/ref/shared/gherkin-features/financial/generate_financial_report.feature` | Future Phase 2 (not extracted) |

### Development Documentation (15 files)
| File | Used For |
|------|----------|
| `/ref/docs/development/setup-guide.md` | Local development setup |
| `/ref/docs/development/testing-guide.md` | Testing standards (unit, integration, E2E, BDD) |
| `/ref/docs/development/database-migrations.md` | Flyway migration standards |
| `/ref/docs/development/java-quarkus/coding-standards.md` | Backend coding standards |
| `/ref/docs/development/typescript-react/coding-standards.md` | Frontend coding standards |
| `/ref/docs/development/kotlin/coding-standards.md` | Android coding standards |
| `/ref/docs/development/swift/coding-standards.md` | iOS coding standards |
| `/ref/docs/development/general/coding-standards.md` | General coding practices |
| `/ref/docs/development/database/coding-standards.md` | Database coding standards |
| `/ref/docs/development/code-review-checklist.md` | Code review checklist |
| `/ref/docs/development/lgpd-compliance.md` | LGPD compliance requirements |
| `/ref/docs/development/troubleshooting.md` | Troubleshooting guide |
| `/ref/docs/development/performance-tuning.md` | Performance optimization |
| `/ref/docs/development/ide-setup.md` | IDE configuration |
| `/ref/docs/development/debugging.md` | Debugging techniques |

### Other Documentation (34 files)
| Category | Files |
|----------|-------|
| **Security** | `/ref/docs/security/audit-logging.md`, `penetration-testing.md`, `incident-response.md` |
| **Deployment** | `/ref/docs/deployment/production-guide.md`, `staging-guide.md`, `rollback-procedures.md`, `monitoring.md`, `logging.md` |
| **Maintenance** | `/ref/docs/maintenance/daily-tasks.md`, `weekly-tasks.md`, `monthly-tasks.md`, `release-checklist.md` |
| **Support** | `/ref/docs/support/faq.md`, `sla.md`, `contact.md`, `troubleshooting-common.md` |
| **Project** | `/ref/README.md`, `CHANGELOG.md`, `CONTRIBUTING.md`, `DOCUMENTATION_STATUS.md`, `DOCUMENTATION_CHECKLIST.md` |

## Coverage Summary

### Documentation Coverage by Phase
- **Phase 1** (Communication + Admin): ✅ Fully covered (Epics 01-05 extracted)
- **Phase 2** (Financial): ⏳ Documented but not extracted (future epics)
- **Phase 3** (Academic): ⏳ Documented but not extracted (future epics)

### Documentation Coverage by Domain
- **Backend**: ✅ Comprehensive (API contracts, architecture, coding standards)
- **Frontend**: ✅ Good (React standards, feature specs)
- **Mobile**: ✅ Good (Android/iOS standards, feature specs)
- **Database**: ✅ Comprehensive (schema designs, migration standards)
- **Infrastructure**: ✅ Comprehensive (Docker, nginx, deployment)
- **Security**: ✅ Good (LGPD, audit logging, penetration testing)

### Documentation Coverage by Type
- **Feature Specs**: ✅ Comprehensive (18 feature docs with user stories, business rules)
- **BDD Scenarios**: ✅ Good (11 Gherkin features covering Phase 1)
- **API Specs**: ✅ Comprehensive (5 OpenAPI specs for all services)
- **Architecture**: ✅ Comprehensive (8 architecture docs covering all aspects)
- **Testing**: ✅ Good (testing guide, coding standards include testing)
- **Deployment**: ✅ Comprehensive (production/staging guides, monitoring)

## Traceability

All planning artifacts include **Sources** sections referencing specific documentation files:
- **Epics**: Reference architecture, design docs, and feature specs
- **Stories**: Reference feature specs, Gherkin scenarios, and API endpoints
- **Tasks**: Reference specific documentation for implementation guidance

This ensures full traceability from planning back to original requirements and design decisions.
