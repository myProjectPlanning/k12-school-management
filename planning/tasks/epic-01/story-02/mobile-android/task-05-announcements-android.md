# Task: Announcements Android (Teacher)

## Tech Domain
mobile-android

## Input
- Feature spec: `/ref/docs/features/communications/class_announcements.md`
- Kotlin, Jetpack Compose, Hilt

## Output
Android Teacher App announcement screens:
- `AnnouncementListScreen` (filterable list)
- `AnnouncementDetailScreen` (view announcement)
- `CreateAnnouncementScreen` (compose new)
- `ScheduleAnnouncementDialog` (date/time picker)
- `PrioritySelector` (NORMAL/IMPORTANT/URGENT)
- `AnnouncementRepository` (Retrofit)
- `AnnouncementViewModel` (business logic)

## Validation
- [ ] Jetpack Compose UI
- [ ] Material 3 design
- [ ] Rich text editor integration
- [ ] Date/time picker for scheduling
- [ ] File picker for attachments
- [ ] Unit tests with JUnit
- [ ] UI tests with Compose Testing

## Sources
- `/ref/docs/features/communications/class_announcements.md`
- `/ref/docs/development/kotlin/coding-standards.md`
