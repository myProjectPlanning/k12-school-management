# Task: School Announcements Android (Admin)

## Tech Domain
mobile-android

## Input
- Feature spec: `/ref/docs/features/communications/school_announcements.md`
- Kotlin, Jetpack Compose, Hilt

## Output
Android App screens for school announcements (admin/staff users):
- `SchoolAnnouncementListScreen` (filterable list)
- `SchoolAnnouncementDetailScreen` (view announcement)
- `CreateSchoolAnnouncementScreen` (compose new)
- `RoleTargetSelector` (multi-select for roles)
- `ScheduleAnnouncementDialog` (date/time picker)
- `PrioritySelector` (NORMAL/IMPORTANT/URGENT)
- `SchoolAnnouncementRepository` (Retrofit)
- `SchoolAnnouncementViewModel` (business logic)

## Validation
- [ ] Jetpack Compose UI with Material 3
- [ ] Role selector shows count per selected role
- [ ] Rich text editor integration
- [ ] Date/time picker for scheduling
- [ ] File picker for attachments
- [ ] Authorization check (only admin/staff can access)
- [ ] Unit tests with JUnit
- [ ] UI tests with Compose Testing

## Sources
- `/ref/docs/features/communications/school_announcements.md`
- `/ref/docs/development/kotlin/coding-standards.md`
