# Task: School Announcements iOS (Admin)

## Tech Domain
mobile-ios

## Input
- Feature spec: `/ref/docs/features/communications/school_announcements.md`
- Swift, SwiftUI, Combine

## Output
iOS App screens for school announcements (admin/staff users):
- `SchoolAnnouncementListView` (filterable list)
- `SchoolAnnouncementDetailView` (view announcement)
- `CreateSchoolAnnouncementView` (compose new)
- `RoleTargetSelector` (multi-select for roles)
- `ScheduleAnnouncementView` (date/time picker)
- `PrioritySelector` (NORMAL/IMPORTANT/URGENT)
- `SchoolAnnouncementService` (URLSession)
- `SchoolAnnouncementViewModel` (Combine)

## Validation
- [ ] SwiftUI UI with Human Interface Guidelines
- [ ] Role selector shows count per selected role
- [ ] Rich text editor integration
- [ ] Date/time picker
- [ ] File picker for attachments
- [ ] Authorization check (only admin/staff can access)
- [ ] Unit tests with XCTest
- [ ] UI tests with XCUITest

## Sources
- `/ref/docs/features/communications/school_announcements.md`
- `/ref/docs/development/swift/coding-standards.md`
