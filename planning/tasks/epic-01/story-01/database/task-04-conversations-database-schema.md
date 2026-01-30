# Task: Conversations Database Schema

## Tech Domain
database

## Input
- Design document: `/ref/docs/plans/2025-01-30-k12-school-management-design.md`
- Feature spec: `/ref/docs/features/communications/direct_messaging.md` (Data Model section)

## Output
PostgreSQL database schema and Flyway migration for Communication Service:
- `conversations` table:
  - id (UUID, PK)
  - tenant_id (UUID, NOT NULL, indexed)
  - type (VARCHAR: DIRECT, CLASS_GROUP)
  - title (VARCHAR)
  - participant_ids (JSONB, array of user UUIDs)
  - created_by_id (UUID, FK to users)
  - created_at (TIMESTAMP, NOT NULL)
  - updated_at (TIMESTAMP, NOT NULL)
- `messages` table:
  - id (UUID, PK)
  - tenant_id (UUID, NOT NULL, indexed)
  - conversation_id (UUID, FK, indexed)
  - sender_id (UUID, NOT NULL, indexed)
  - content (TEXT)
  - type (VARCHAR: TEXT, IMAGE, FILE)
  - status (VARCHAR: SENT, DELIVERED, READ, FAILED)
  - created_at (TIMESTAMP, NOT NULL, indexed)
  - updated_at (TIMESTAMP, NOT NULL)
- `message_attachments` table:
  - id (UUID, PK)
  - message_id (UUID, FK)
  - file_url (VARCHAR, NOT NULL)
  - file_name (VARCHAR, NOT NULL)
  - file_size (BIGINT, NOT NULL)
  - mime_type (VARCHAR, NOT NULL)
  - created_at (TIMESTAMP, NOT NULL)
- `message_receipts` table:
  - id (UUID, PK)
  - message_id (UUID, FK)
  - user_id (UUID, NOT NULL)
  - read_at (TIMESTAMP)
  - delivered_at (TIMESTAMP, NOT NULL)
  - UNIQUE(message_id, user_id)

## Validation
- [ ] Flyway migration script: `V1__create_conversations_tables.sql`
- [ ] All tables have tenant_id column
- [ ] Indexes on tenant_id for all tables
- [ ] Foreign key constraints defined
- [ ] Unique constraints where appropriate
- [ ] JSONB fields indexed for participant_ids lookups
- [ ] Migration tested on PostgreSQL 15+
- [ ] Rollback script included

## Sources
- `/ref/docs/plans/2025-01-30-k12-school-management-design.md` (database schema section)
- `/ref/docs/features/communications/direct_messaging.md` (data model)
- `/ref/docs/development/database-migrations.md` (migration standards)
