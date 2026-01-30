# Epic: Student Administration

## Value
Enables efficient school administration by digitizing student records and attendance tracking. Automates attendance notifications to parents, reducing manual communication and ensuring parents are immediately informed of absences. Provides comprehensive student profiles accessible to authorized staff.

## Primary Capability
Establishes core student information management including student records, class enrollment, and daily attendance tracking with automated parent notifications.

## Depends On
- **Epic 04: User & Identity Management** (parent accounts linked to students)
- **Epic 05: School Administration** (school configuration, class management)
- **Epic 02: Notification System** (attendance absence alerts)

## Enables
- **Epic 01: School Communication** (parent linking for messaging)
- Future: Academic records (grades, assessments)
- Future: Financial management (tuition per student)
- Future: Reporting and analytics

## Success Metric
- **Week 1**: 100% of students have digital records
- **Week 2**: 90%+ of attendance marked before 10 AM daily
- **Week 4**: 95%+ of absence notifications sent within 10 minutes
- **Month 3**: 80%+ of parents view child's attendance at least once

## Exit Criteria
- [ ] Admins can create student profiles
- [ ] Parents can be linked to students (1+ parents)
- [ ] Students can be enrolled in classes
- [ ] Teachers can mark daily attendance
- [ ] Attendance codes (present/absent/excused/late) work
- [ ] Parents receive automatic absence notifications
- [ ] Attendance history is viewable by parents/teachers
- [ ] Monthly attendance reports are generated
- [ ] Attendance rate is calculated automatically
- [ ] Bulk attendance marking is supported
- [ ] Attendance cannot be marked for future dates

## Iterations

### Foundation
- Student records (CRUD)
- Parent-student linking
- Class enrollment

### Minimal
- Daily attendance marking (individual)
- Attendance codes and notes
- Parent absence notifications (via Notification System)

### Expansion
- Bulk attendance marking
- Attendance history and reports
- Monthly attendance summaries
- Attendance rate calculation

### Hardening
- Attendance pattern analysis
- Export to PDF
- Multi-period attendance (Phase 2)
- Attendance calendar visualization

## Sources

### Feature Documentation
- `/ref/docs/features/admin/student_records.md`
- `/ref/docs/features/admin/student_attendance.md`
- `/ref/docs/features/admin/class_management.md`

### Gherkin Scenarios
- `/ref/shared/gherkin-features/admin/student_attendance.feature`
- `/ref/shared/gherkin-features/admin/user_management.feature` (parent linking)

### API Contracts
- `/ref/shared/api-contracts/admin-service.yaml`

### Architecture
- `/ref/docs/architecture/system-overview.md` (Admin Service)
- `/ref/docs/plans/2025-01-30-k12-school-management-design.md` (Database schema)

### Design
- `/ref/docs/plans/2025-01-30-k12-school-management-design.md` (Admin Service data model)
