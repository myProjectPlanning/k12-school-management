# Task: Attendance Android (Teacher)

## Tech Domain
mobile-android

## Input
- Feature spec: `/ref/docs/features/admin/student_attendance.md`
- Kotlin, Jetpack Compose, Hilt

## Output
Android Teacher App attendance screens:
- `ClassListScreen` (show teacher's classes)
- `MarkAttendanceScreen` (mark attendance for class)
- `StudentAttendanceItem` (individual student with status selector)
- `QuickMarkAllButton` (mark all present)
- `AttendanceStatusDialog` (select PRESENT/ABSENT/EXCUSED/LATE)
- `AttendanceNoteDialog` (add notes)
- `AttendanceHistoryScreen` (view student history)
- `AttendanceReportScreen` (monthly report)
- `AttendanceCalendarView` (color-coded calendar)
- `AttendanceRepository` (Retrofit)
- `AttendanceViewModel` (business logic)

## Validation
- [ ] Jetpack Compose UI with Material 3
- [ ] Quick mark all optimized (bulk operation)
- [ ] Status selector shows all 4 options
- [ ] Notes dialog for explanations
- [ ] Calendar view color-coded by status
- [ ] Offline support (save locally, sync when online)
- [ ] Only assigned teachers can access
- [ ] Unit tests with JUnit
- [ ] UI tests with Compose Testing

## Sources
- `/ref/docs/features/admin/student_attendance.md`
- `/ref/docs/development/kotlin/coding-standards.md`
