# Task: Notifications Database Schema

## Tech Domain
database

## Input
- Design document: `/ref/docs/plans/2025-01-30-k12-school-management-design.md`
- Feature spec: `/ref/docs/features/notifications/push_notifications.md`

## Output
PostgreSQL schema and Flyway migration for Notification Service:
- `notifications` table:
  - id (UUID, PK)
  - tenant_id (UUID, NOT NULL, indexed)
  - user_id (UUID, NOT NULL, indexed)
  - type (VARCHAR: MESSAGE, ANNOUNCEMENT, ATTENDANCE, SYSTEM)
  - title (VARCHAR, NOT NULL)
  - content (TEXT)
  - data (JSONB)
  - priority (VARCHAR: NORMAL, IMPORTANT, URGENT)
  - status (VARCHAR: PENDING, SENT, DELIVERED, FAILED)
  - channel (VARCHAR: PUSH, EMAIL, SMS)
  - scheduled_at (TIMESTAMP)
  - sent_at (TIMESTAMP)
  - created_at (TIMESTAMP, NOT NULL)
- `notification_devices` table:
  - id (UUID, PK)
  - user_id (UUID, NOT NULL, indexed)
  - device_token (VARCHAR, NOT NULL)
  - platform (VARCHAR: ANDROID, IOS)
  - app_version (VARCHAR)
  - os_version (VARCHAR)
  - enabled (BOOLEAN, DEFAULT TRUE)
  - created_at (TIMESTAMP, NOT NULL)
  - last_used_at (TIMESTAMP)
  - UNIQUE(user_id, device_token)
- `notification_preferences` table:
  - id (UUID, PK)
  - user_id (UUID, NOT NULL, indexed)
  - notification_type (VARCHAR, NOT NULL)
  - push_enabled (BOOLEAN, DEFAULT TRUE)
  - email_enabled (BOOLEAN, DEFAULT TRUE)
  - quiet_hours_start (TIME)
  - quiet_hours_end (TIME)
  - email_digest (VARCHAR: IMMEDIATE, DAILY, WEEKLY, NEVER)
  - UNIQUE(user_id, notification_type)

## Validation
- [ ] Flyway migration: `V1__create_notifications_tables.sql`
- [ ] All tables have tenant_id (except notification_devices which is user-scoped)
- [ ] Indexes on user_id for all tables
- [ ] Unique constraint on (user_id, device_token)
- [ ] JSONB data indexed for querying

## Sources
- `/ref/docs/plans/2025-01-30-k12-school-management-design.md`
- `/ref/docs/features/notifications/push_notifications.md`
