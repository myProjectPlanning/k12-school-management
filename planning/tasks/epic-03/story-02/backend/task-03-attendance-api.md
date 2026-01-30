# Task: Attendance API

## Tech Domain
backend

## Input
- OpenAPI spec: `/ref/shared/api-contracts/admin-service.yaml`
- Feature spec: `/ref/docs/features/admin/student_attendance.md`
- Gherkin scenarios: `/ref/shared/gherkin-features/admin/student_attendance.feature`

## Output
RESTful API endpoints for attendance in Admin Service:
- `POST /api/v1/admin/attendance/mark` - Mark attendance (single or bulk)
- `GET /api/v1/admin/attendance/{student_id}` - Get student attendance (date range)
- `GET /api/v1/admin/attendance/class/{class_id}` - Get class attendance
- `PATCH /api/v1/admin/attendance/{record_id}` - Modify attendance (same day only)
- `GET /api/v1/admin/attendance/report/monthly` - Monthly report
- `GET /api/v1/admin/attendance/report/daily` - Daily school-wide report

## Validation
- [ ] JWT authentication required
- [ ] Authorization: TEACHER (own class), ADMIN (all), STAFF (view all)
- [ ] Cannot mark attendance for future dates
- [ ] Cannot mark same day twice (return existing)
- [ ] Bulk marking completes < 3 seconds for 25 students
- [ ] Attendance rate calculated correctly
- [ ] Publishes `admin.attendance.marked` event

## Sources
- `/ref/shared/api-contracts/admin-service.yaml`
- `/ref/docs/features/admin/student_attendance.md`
- `/ref/shared/gherkin-features/admin/student_attendance.feature`
