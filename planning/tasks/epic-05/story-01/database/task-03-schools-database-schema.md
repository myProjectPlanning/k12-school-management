# Task: Schools Database Schema

## Tech Domain
database

## Input
- Design document: `/ref/docs/plans/2025-01-30-k12-school-management-design.md`
- Architecture: `/ref/docs/architecture/multitenancy.md`

## Output
PostgreSQL schema and Flyway migration for School Service:
- `schools` table:
  - id (UUID, PK)
  - subdomain (VARCHAR, NOT NULL, UNIQUE)
  - name (VARCHAR, NOT NULL)
  - cnpj (VARCHAR) - Brazilian tax ID
  - address (JSONB)
  - phone (VARCHAR)
  - email (VARCHAR)
  - logo_url (VARCHAR)
  - settings_json (JSONB)
  - status (VARCHAR: ACTIVE, SUSPENDED, TRIAL)
  - created_at (TIMESTAMP, NOT NULL)
  - updated_at (TIMESTAMP, NOT NULL)
- `school_configurations` table:
  - id (UUID, PK)
  - school_id (UUID, NOT NULL, FK to schools)
  - key (VARCHAR, NOT NULL)
  - value (JSONB, NOT NULL)
  - created_at (TIMESTAMP, NOT NULL)
  - UNIQUE(school_id, key)

## Validation
- [ ] Flyway migration: `V1__create_schools_tables.sql`
- [ ] subdomain unique and indexed
- [ ] settings_json for flexible configuration
- [ ] school_configurations for key-value pairs
- [ ] Index on subdomain for fast tenant lookup

## Sources
- `/ref/docs/plans/2025-01-30-k12-school-management-design.md`
- `/ref/docs/architecture/multitenancy.md`
