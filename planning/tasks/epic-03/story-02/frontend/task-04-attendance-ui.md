# Task: Attendance UI (Teacher)

## Tech Domain
frontend

## Input
- Feature spec: `/ref/docs/features/admin/student_attendance.md`
- React, TypeScript, Panda CSS, Radix UI

## Output
React components for attendance marking in Web Admin Panel (Teacher view):
- `AttendanceListPage` component (show all classes)
- `ClassAttendancePage` component (mark attendance for class)
- `StudentAttendanceCard` component (individual student with status selector)
- `QuickMarkAllButton` component (mark all present)
- `AttendanceStatusSelector` component (PRESENT/ABSENT/EXCUSED/LATE)
- `AttendanceNoteDialog` component (add notes to attendance)
- `AttendanceHistoryPage` component (view student attendance history)
- `MonthlyReportPage` component (view monthly attendance report)
- `AttendanceCalendar` component (color-coded calendar view)
- TanStack Query integration for API calls
- Zustand store for state management

## Validation
- [ ] TypeScript with strict types
- [ ] Quick mark all completes within 3 seconds for 25 students
- [ ] Cannot mark for future dates (date picker limits)
- [ ] Cannot mark same day twice (shows existing attendance)
- [ ] Attendance codes selectable (radio buttons or dropdown)
- [ ] Notes dialog for adding explanations
- [ ] History view shows calendar with color coding
- [ ] Monthly report shows attendance rate
- [ ] Only assigned teachers can mark (authorization check)
- [ ] Responsive design (works on tablets)
- [ ] WCAG 2.1 AA compliant
- [ ] Unit tests with Vitest
- [ ] E2E tests with Playwright

## Sources
- `/ref/docs/features/admin/student_attendance.md`
- `/ref/docs/development/typescript-react/coding-standards.md`
