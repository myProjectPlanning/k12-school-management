# Story: Daily Attendance Tracking

## Outcome
Teachers can mark daily attendance for their classes. Attendance codes include present, absent, excused, and late. Parents receive automatic notifications when children are marked absent. Teachers can add notes to attendance records. Attendance history is viewable by teachers and parents.

## Scope

### Included
- Mark attendance for entire class (quick mark all present)
- Mark individual student attendance
- Attendance codes: PRESENT, ABSENT, EXCUSED, LATE
- Add notes to attendance records
- Modify attendance same-day only
- Parent notification for ABSENT status
- View attendance history (student and class)
- Monthly attendance reports
- Attendance rate calculation
- Bulk attendance marking for multiple days

### Out of Scope
- Attendance by period (not just daily) (Phase 2)
- Automated attendance from check-in system (Phase 2)
- Parent excuse notes upload (Phase 2)
- Attendance approval workflow (Phase 2)
- Multi-teacher class attendance (Phase 2)

## Test Reference
- `/ref/shared/gherkin-features/admin/student_attendance.feature`
  - Teacher marks all students present
  - Teacher marks absent student (parent notified)
  - Teacher marks absent with justification (no notification)
  - Teacher marks late student
  - Teacher views attendance history for student
  - Teacher views monthly attendance report
  - Parent views child's attendance
  - Bulk mark attendance for multiple days
  - Bulk mark attendance for entire class
  - Attendance notification preferences
  - Admin views school-wide attendance
  - Cannot mark attendance for future date
  - Cannot mark attendance twice for same day

## Release Condition
- [ ] Teacher can mark attendance for class
- [ ] Quick mark all present works
- [ ] Individual student marking works
- [ ] Attendance codes are saved correctly
- [ ] Notes are saved with attendance
- [ ] Parents receive notification for ABSENT status
- [ ] Parents do NOT receive notification for EXCUSED status
- [ ] Teachers can view attendance history
- [ ] Parents can view child's attendance
- [ ] Monthly report is generated
- [ ] Attendance rate is calculated correctly
- [ ] Cannot mark attendance for future dates
- [ ] Cannot mark same day twice
- [ ] Bulk marking completes within 3 seconds
- [ ] All attendance data is tenant-isolated

## Sources

### Feature Documentation
- `/ref/docs/features/admin/student_attendance.md`

### API Endpoints
- `POST /api/v1/admin/attendance/mark` - Mark attendance (single or bulk)
- `GET /api/v1/admin/attendance/{student_id}` - Get student attendance (date range filter)
- `GET /api/v1/admin/attendance/class/{class_id}` - Get class attendance (date filter)
- `PATCH /api/v1/admin/attendance/{record_id}` - Modify attendance (same day only)
- `GET /api/v1/admin/attendance/report/monthly` - Monthly report
- `GET /api/v1/admin/attendance/report/daily` - Daily school-wide report

### Events
- `admin.attendance.marked` → Notification Service checks status and sends notification if ABSENT
- `admin.attendance.updated` → Notification Service updates notification if status changes

### Database Schema
- `attendance_records` table (id, tenant_id, student_id, class_id, date, status, notes, marked_by_id, created_at)
- Index on (tenant_id, student_id, date) for performance

### Attendance Rate Calculation
```java
attendanceRate = (presentDays / totalSchoolDays) * 100
excusedAbsences excluded from calculation
late days counted as present
```

### Categories
- Excellent: 95% - 100%
- Good: 85% - 94%
- Warning: 70% - 84%
- Critical: < 70%

### Notification Logic
```java
if (attendance.status == ABSENT) {
    notificationService.sendPushNotification(
        parent.getId(),
        "Absence Alert",
        student.getName() + " was absent today"
    );
}
```
