# Task: Users Database Schema

## Tech Domain
database

## Input
- Design document: `/ref/docs/plans/2025-01-30-k12-school-management-design.md`
- Feature spec: `/ref/docs/features/admin/user_management.md`

## Output
PostgreSQL schema and Flyway migration for Identity Service:
- `users` table:
  - id (UUID, PK)
  - tenant_id (UUID, NOT NULL, indexed)
  - email (VARCHAR, NOT NULL, UNIQUE across all tenants)
  - password_hash (VARCHAR, NOT NULL)
  - full_name (VARCHAR, NOT NULL)
  - phone (VARCHAR)
  - role (VARCHAR: ADMIN, TEACHER, STAFF, PARENT)
  - status (VARCHAR: PENDING_ACTIVATION, ACTIVE, SUSPENDED)
  - created_at (TIMESTAMP, NOT NULL)
  - updated_at (TIMESTAMP, NOT NULL)
- `roles` table:
  - id (UUID, PK)
  - name (VARCHAR, NOT NULL, UNIQUE)
  - permissions_json (JSONB, NOT NULL)
- `user_sessions` table:
  - id (UUID, PK)
  - user_id (UUID, NOT NULL, indexed)
  - token_hash (VARCHAR, NOT NULL)
  - expires_at (TIMESTAMP, NOT NULL)
  - created_at (TIMESTAMP, NOT NULL)

## Validation
- [ ] Flyway migration: `V1__create_users_tables.sql`
- [ ] email unique globally (not just per tenant)
- [ ] password_hash: bcrypt with salt rounds = 12
- [ ] Indexes on tenant_id and user_id for performance
- [ ] Foreign key from user_sessions to users

## Sources
- `/ref/docs/plans/2025-01-30-k12-school-management-design.md`
- `/ref/docs/features/admin/user_management.md`
