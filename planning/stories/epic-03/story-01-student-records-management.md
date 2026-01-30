# Story: Student Records Management

## Outcome
School administrators can create and manage student profiles. Parents can be linked to students (one or more parents/guardians). Students can be enrolled in classes. Authorized staff can view student information.

## Scope

### Included
- Create student profile (name, birth date, enrollment code)
- Link parents to students (1-2 parents)
- Enroll students in classes
- Update student information
- View student profiles
- Parent can only see their own children
- Teachers can only see students in their classes
- Student status (ACTIVE, INACTIVE, GRADUATED, TRANSFERRED)

### Out of Scope
- Student photos (Phase 2)
- Detailed student history (academic, disciplinary) (Phase 3)
- Student enrollment forms (Phase 2)
- Sibling linking (Phase 2)
- Custom student fields (Phase 2)

## Test Reference
- `/ref/shared/gherkin-features/admin/user_management.feature` (parent linking scenarios)
  - Admin invites parent of existing student
  - Admin invites both parents for student
  - Parent linked to student
  - Parent only sees their child's information

## Release Condition
- [ ] Admin can create student profile
- [ ] Admin can link parent to student
- [ ] Admin can link both parents to student
- [ ] Admin can enroll student in class
- [ ] Admin can update student information
- [ ] Teachers can view students in their classes
- [ ] Parents can only view their own children
- [ ] Student enrollment code is unique
- [ ] Student status can be changed
- [ ] All data is filtered by tenant_id

## Sources

### Feature Documentation
- `/ref/docs/features/admin/student_records.md`

### API Endpoints
- `POST /api/v1/admin/students` - Create student
- `GET /api/v1/admin/students` - List students (filterable by class, status)
- `GET /api/v1/admin/students/{id}` - Get student
- `PATCH /api/v1/admin/students/{id}` - Update student
- `POST /api/v1/admin/students/{id}/parents` - Link parent
- `DELETE /api/v1/admin/students/{id}/parents/{parent_id}` - Unlink parent
- `POST /api/v1/admin/students/{id}/enroll` - Enroll in class

### Database Schema
- `students` table (id, tenant_id, first_name, last_name, birth_date, enrollment_code, parent_ids JSON, class_id, status, created_at)
- `classes` table (id, tenant_id, name, grade_level, teacher_id, academic_year, capacity, created_at)

### Authorization
- ADMIN: Full CRUD on all students in tenant
- TEACHER: Read-only access to students in their classes
- STAFF: Read-only access to all students in tenant
- PARENT: Read-only access to their own children

### Validation
- enrollment_code must be unique per tenant
- birth_date cannot be in future
- At least one parent must be linked for active students
- class_id must belong to same tenant
