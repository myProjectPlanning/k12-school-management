# Task: User Lifecycle Database Updates

## Tech Domain
database

## Input
- Design document: `/ref/docs/plans/2025-01-30-k12-school-management-design.md`
- Feature spec: `/ref/docs/features/admin/user_management.md`

## Output
PostgreSQL schema updates and Flyway migration for user lifecycle:
- Extend `users` table:
  - status values include: PENDING_ACTIVATION, ACTIVE, SUSPENDED
  - invited_at (TIMESTAMP) - when invitation was sent
  - invited_by_id (UUID, FK to users) - who invited
  - activated_at (TIMESTAMP) - when account was activated
  - last_login_at (TIMESTAMP) - track last login
- `user_activity_log` table:
  - id (UUID, PK)
  - user_id (UUID, NOT NULL, indexed)
  - action (VARCHAR: USER_CREATED, USER_UPDATED, USER_DEACTIVATED, PASSWORD_CHANGED, LOGIN_SUCCESS, LOGIN_FAILED)
  - details_json (JSONB) - additional context
  - ip_address (VARCHAR)
  - user_agent (VARCHAR)
  - created_at (TIMESTAMP, NOT NULL, indexed)
- Indexes:
  - users(status, created_at) for filtering
  - user_activity_log(user_id, created_at) for activity queries
  - user_activity_log(action, created_at) for audit queries

## Validation
- [ ] Flyway migration: `V2__add_user_lifecycle_fields.sql`
- [ ] status column constraints enforced
- [ ] Foreign key to users (invited_by_id)
- [ ] Indexes optimize common queries
- [ ] Activity log retention policy (1 year)
- [ ] Migration includes rollback script

## Sources
- `/ref/docs/plans/2025-01-30-k12-school-management-design.md`
- `/ref/docs/features/admin/user_management.md`
- `/ref/docs/development/database-migrations.md`
