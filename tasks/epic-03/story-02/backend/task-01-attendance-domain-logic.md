# Task: Attendance Domain Logic

## Tech Domain
backend

## Input
- Feature spec: `/ref/docs/features/admin/student_attendance.md`
- Gherkin scenarios: `/ref/shared/gherkin-features/admin/student_attendance.feature`

## Output
Domain logic for attendance in Admin Service:
- Attendance entity with value objects (AttendanceStatus, AttendanceCode)
- AttendanceService with business rules:
  - Cannot mark attendance for future dates
  - Cannot mark same student twice for same day (return existing)
  - Bulk marking completes within 3 seconds for 25 students
  - Same-day modification allowed (update existing record)
  - Attendance codes: PRESENT, ABSENT, EXCUSED, LATE
- Attendance rate calculation:
  - (presentDays / totalSchoolDays) * 100
  - Excused absences excluded from calculation
  - Late days counted as present
- AttendanceRepository interface (Panache implementation)
- Domain events: AttendanceMarkedEvent, AttendanceUpdatedEvent

## Validation
- [ ] Domain entities follow hexagonal architecture
- [ ] Business rules enforced in domain layer
- [ ] Domain events published to RabbitMQ
- [ ] Unit tests for all business rules
- [ ] Attendance rate calculation accurate
- [ ] Bulk marking optimized for performance
- [ ] Modification window enforced (same day only)

## Sources
- `/ref/docs/features/admin/student_attendance.md`
- `/ref/shared/gherkin-features/admin/student_attendance.feature`
- `/ref/docs/architecture/microservices.md` (hexagonal architecture)
