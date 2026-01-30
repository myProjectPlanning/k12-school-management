# Task: Attendance View iOS (Parent)

## Tech Domain
mobile-ios

## Input
- Feature spec: `/ref/docs/features/admin/student_attendance.md` (Parent user stories)
- Swift, SwiftUI, Combine

## Output
iOS Parent App attendance screens:
- `ChildAttendanceView` (view child's attendance)
- `AttendanceCalendarView` (color-coded calendar)
- `AttendanceRateView` (show attendance rate with category)
- `AttendanceHistoryView` (list of attendance records)
- `AttendanceFilterDialog` (filter by date range)
- `AttendanceService` (URLSession)
- `AttendanceViewModel` (Combine)

## Validation
- [ ] SwiftUI UI with Human Interface Guidelines
- [ ] Calendar color-coded (green=present, red=absent, yellow=late)
- [ ] Attendance rate displayed with category (Excellent/Good/Warning/Critical)
- [ ] Parents can only see their own children
- [ ] Filter by date range works
- [ ] Pull to refresh
- [ ] Offline support (SwiftData cache)
- [ ] Unit tests with XCTest
- [ ] UI tests with XCUITest

## Sources
- `/ref/docs/features/admin/student_attendance.md`
- `/ref/docs/development/swift/coding-standards.md`
