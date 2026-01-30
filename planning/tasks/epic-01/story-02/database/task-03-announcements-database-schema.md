# Task: Announcements Database Schema

## Tech Domain
database

## Input
- Design document: `/ref/docs/plans/2025-01-30-k12-school-management-design.md`
- Feature spec: `/ref/docs/features/communications/class_announcements.md`

## Output
PostgreSQL schema and Flyway migration for announcements:
- Extend `announcements` table:
  - id (UUID, PK)
  - tenant_id (UUID, NOT NULL, indexed)
  - school_id (UUID, NOT NULL)
  - author_id (UUID, NOT NULL, indexed)
  - title (VARCHAR, NOT NULL)
  - content (TEXT, rich text HTML)
  - priority (VARCHAR: NORMAL, IMPORTANT, URGENT)
  - target_audience (JSONB: class_ids[])
  - type (VARCHAR: CLASS, SCHOOL)
  - published_at (TIMESTAMP)
  - expires_at (TIMESTAMP)
  - status (VARCHAR: DRAFT, SCHEDULED, PUBLISHED, EXPIRED)
  - created_at (TIMESTAMP, NOT NULL)
  - updated_at (TIMESTAMP, NOT NULL)

## Validation
- [ ] Flyway migration: `V2__create_announcements_table.sql` (or extend existing)
- [ ] tenant_id indexed
- [ ] author_id indexed
- [ ] Index on (tenant_id, status, published_at) for queries
- [ ] Rich text stored as HTML (sanitized on input)

## Sources
- `/ref/docs/plans/2025-01-30-k12-school-management-design.md`
- `/ref/docs/features/communications/class_announcements.md`
