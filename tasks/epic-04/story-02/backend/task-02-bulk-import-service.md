# Task: Bulk CSV Import Service

## Tech Domain
backend

## Input
- Feature spec: `/ref/docs/features/admin/user_management.md` (Bulk Import section)
- CSV format specification from feature docs

## Output
Bulk user import service in Identity Service:
- `UserImportService` - processes CSV file uploads
- CSV format validation:
  - Required columns: email, name, role
  - Optional columns: phone, student_enrollment_code
  - Validates email format and uniqueness
  - Validates role values (ADMIN, TEACHER, STAFF, PARENT)
  - Validates student_enrollment_code for PARENT role
- Batch processing (insert in batches of 10)
- Transaction rollback on error (all-or-nothing)
- Import summary generation:
  - Total rows processed
  - Success count
  - Failed count with error messages
- Email sending (invitation emails for all successful imports)
- Progress tracking for large imports
- Error handling and detailed error reporting

## Validation
- [ ] CSV parsing handles quoted strings
- [ ] Email uniqueness checked across all tenants
- [ ] Role validation enforced
- [ ] student_enrollment_code validated for PARENT role
- [ ] Transaction rollback on any validation error
- [ ] Batch inserts for performance
- [ ] Import summary accurate
- [ ] Invitation emails sent only for successful rows
- [ ] Import limited to 100 users per file
- [ ] Unit tests for all validation scenarios
- [ ] Integration tests with sample CSV files

## Sources
- `/ref/docs/features/admin/user_management.md`
- `/ref/shared/gherkin-features/admin/user_management.feature`
