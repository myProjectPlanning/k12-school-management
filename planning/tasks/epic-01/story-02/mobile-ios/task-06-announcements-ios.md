# Task: Announcements iOS (Teacher)

## Tech Domain
mobile-ios

## Input
- Feature spec: `/ref/docs/features/communications/class_announcements.md`
- Swift, SwiftUI, Combine

## Output
iOS Teacher App announcement screens:
- `AnnouncementListView` (filterable list)
- `AnnouncementDetailView` (view announcement)
- `CreateAnnouncementView` (compose new)
- `ScheduleAnnouncementView` (date/time picker)
- `PrioritySelector` (NORMAL/IMPORTANT/URGENT)
- `AnnouncementService` (URLSession)
- `AnnouncementViewModel` (Combine)

## Validation
- [ ] SwiftUI UI
- [ ] Human Interface Guidelines
- [ ] Rich text editor integration
- [ ] Date/time picker
- [ ] File picker for attachments
- [ ] Unit tests with XCTest
- [ ] UI tests with XCUITest

## Sources
- `/ref/docs/features/communications/class_announcements.md`
- `/ref/docs/development/swift/coding-standards.md`
