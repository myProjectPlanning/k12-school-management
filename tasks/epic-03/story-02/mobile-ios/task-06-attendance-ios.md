# Task: Attendance iOS (Teacher)

## Tech Domain
mobile-ios

## Input
- Feature spec: `/ref/docs/features/admin/student_attendance.md`
- Swift, SwiftUI, Combine

## Output
iOS Teacher App attendance screens:
- `ClassListView` (show teacher's classes)
- `MarkAttendanceView` (mark attendance for class)
- `StudentAttendanceItem` (individual student with status selector)
- `QuickMarkAllButton` (mark all present)
- `AttendanceStatusDialog` (select PRESENT/ABSENT/EXCUSED/LATE)
- `AttendanceNoteDialog` (add notes)
- `AttendanceHistoryView` (view student history)
- `AttendanceReportView` (monthly report)
- `AttendanceCalendarView` (color-coded calendar)
- `AttendanceService` (URLSession)
- `AttendanceViewModel` (Combine)

## Validation
- [ ] SwiftUI UI with Human Interface Guidelines
- [ ] Quick mark all optimized (bulk operation)
- [ ] Status selector shows all 4 options
- [ ] Notes dialog for explanations
- [ ] Calendar view color-coded by status
- [ ] Offline support (SwiftData, sync when online)
- [ ] Only assigned teachers can access
- [ ] Unit tests with XCTest
- [ ] UI tests with XCUITest

## Sources
- `/ref/docs/features/admin/student_attendance.md`
- `/ref/docs/development/swift/coding-standards.md`
