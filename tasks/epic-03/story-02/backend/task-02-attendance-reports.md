# Task: Attendance Reports Service

## Tech Domain
backend

## Input
- Feature spec: `/ref/docs/features/admin/student_attendance.md` (Reports section)
- Report format requirements

## Output
Attendance report generation in Admin Service:
- `AttendanceReportService` - generates various reports
- Report types:
  - Daily Attendance: All students for specific date
  - Monthly Summary: By student or class
  - Absence Report: Students with excessive absences
  - Attendance Rate: Class and individual statistics
- PDF generation:
  - School branding (logo, name)
  - Report title and date range
  - Student/class information
  - Attendance statistics (present, absent, excused, late)
  - Attendance rate with category (Excellent/Good/Warning/Critical)
- Export formats: PDF, Excel
- Report caching (Redis, 15 min TTL)
- Scheduled report generation (for daily/weekly automated reports)

## Validation
- [ ] Daily report shows all students in class
- [ ] Monthly report aggregates by month
- [ ] Absence report identifies students with < 70% attendance
- [ ] PDF includes school branding
- [ ] Report generation completes < 5 seconds for class report
- [ ] Reports cached for performance
- [ ] Excel export includes all data
- [ ] Unit tests for all report types
- [ ] Integration tests verify PDF generation

## Sources
- `/ref/docs/features/admin/student_attendance.md`
