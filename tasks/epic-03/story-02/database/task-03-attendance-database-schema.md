# Task: Attendance Database Schema

## Tech Domain
database

## Input
- Design document: `/ref/docs/plans/2025-01-30-k12-school-management-design.md`
- Feature spec: `/ref/docs/features/admin/student_attendance.md`

## Output
PostgreSQL schema and Flyway migration for attendance:
- `attendance_records` table:
  - id (UUID, PK)
  - tenant_id (UUID, NOT NULL, indexed)
  - student_id (UUID, NOT NULL, indexed)
  - class_id (UUID, NOT NULL, indexed)
  - date (DATE, NOT NULL, indexed)
  - status (VARCHAR: PRESENT, ABSENT, EXCUSED, LATE)
  - notes (TEXT)
  - marked_by_id (UUID, NOT NULL, indexed)
  - created_at (TIMESTAMP, NOT NULL)
  - updated_at (TIMESTAMP, NOT NULL)
  - UNIQUE(student_id, date) - cannot mark twice for same day
- Indexes:
  - (tenant_id, student_id, date) for student queries
  - (tenant_id, class_id, date) for class queries
  - (tenant_id, date, status) for reporting queries

## Validation
- [ ] Flyway migration: `V2__create_attendance_tables.sql`
- [ ] Unique constraint prevents duplicate marking
- [ ] All tables have tenant_id indexed
- [ ] Indexes optimize common query patterns
- [ ] Date constraint prevents future dates (checked in application)
- [ ] Migration includes rollback script

## Sources
- `/ref/docs/plans/2025-01-30-k12-school-management-design.md`
- `/ref/docs/features/admin/student_attendance.md`
- `/ref/docs/development/database-migrations.md`
