# Task: Student Records API

## Tech Domain
backend

## Input
- OpenAPI spec: `/ref/shared/api-contracts/admin-service.yaml`
- Feature spec: `/ref/docs/features/admin/student_records.md`

## Output
RESTful API endpoints for student records in Admin Service:
- `POST /api/v1/admin/students` - Create student
- `GET /api/v1/admin/students` - List students (filterable by class, status)
- `GET /api/v1/admin/students/{id}` - Get student
- `PATCH /api/v1/admin/students/{id}` - Update student
- `POST /api/v1/admin/students/{id}/parents` - Link parent to student
- `DELETE /api/v1/admin/students/{id}/parents/{parent_id}` - Unlink parent
- `POST /api/v1/admin/students/{id}/enroll` - Enroll student in class

## Validation
- [ ] JWT authentication required
- [ ] Authorization: ADMIN (full), TEACHER (read own class), PARENT (read own children)
- [ ] enrollment_code unique per tenant
- [ ] Parent linking validates parent exists
- [ ] Class enrollment validates class belongs to tenant
- [ ] All queries filtered by tenant_id

## Sources
- `/ref/shared/api-contracts/admin-service.yaml`
- `/ref/docs/features/admin/student_records.md`
