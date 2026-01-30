# Task: Students Database Schema

## Tech Domain
database

## Input
- Design document: `/ref/docs/plans/2025-01-30-k12-school-management-design.md`
- Feature spec: `/ref/docs/features/admin/student_records.md`

## Output
PostgreSQL schema and Flyway migration for Admin Service:
- `students` table:
  - id (UUID, PK)
  - tenant_id (UUID, NOT NULL, indexed)
  - first_name (VARCHAR, NOT NULL)
  - last_name (VARCHAR, NOT NULL)
  - birth_date (DATE)
  - enrollment_code (VARCHAR, NOT NULL, UNIQUE per tenant)
  - parent_ids (JSONB, array of parent UUIDs)
  - class_id (UUID, FK to classes)
  - status (VARCHAR: ACTIVE, INACTIVE, GRADUATED, TRANSFERRED)
  - created_at (TIMESTAMP, NOT NULL)
  - updated_at (TIMESTAMP, NOT NULL)
- `classes` table:
  - id (UUID, PK)
  - tenant_id (UUID, NOT NULL, indexed)
  - name (VARCHAR, NOT NULL)
  - grade_level (VARCHAR)
  - teacher_id (UUID, FK to users)
  - academic_year (VARCHAR)
  - capacity (INTEGER)
  - created_at (TIMESTAMP, NOT NULL)

## Validation
- [ ] Flyway migration: `V1__create_students_tables.sql`
- [ ] enrollment_code unique with partial index on tenant_id
- [ ] Foreign keys to classes table
- [ ] JSONB parent_ids indexed for querying

## Sources
- `/ref/docs/plans/2025-01-30-k12-school-management-design.md`
- `/ref/docs/features/admin/student_records.md`
