# Task: Teacher Messaging iOS

## Tech Domain
mobile-ios

## Input
- Feature spec: `/ref/docs/features/communications/direct_messaging.md`
- Tech stack: Swift, SwiftUI, Combine, SwiftData, URLSession

## Output
iOS Teacher App messaging screens:
- `ConversationListView` (SwiftUI)
- `MessageThreadView` (Chat UI)
- `MessageComposer` (with attachment support)
- `ConversationService` (URLSession API calls)
- `SwiftData` models for local message cache
- `NotificationService` (APNs token handling)
- ViewModels with Combine business logic
- Navigation (SwiftUI Navigation)
- Offline support (SwiftData sync when online)

## Validation
- [ ] Swift code follows SwiftUI + Combine patterns
- [ ] SwiftUI UI with Human Interface Guidelines
- [ ] SwiftData for offline message cache
- [ ] URLSession for API calls
- [ ] Background URL session for uploads
- [ ] APNs token registration and handling
- [ ] Unit tests with XCTest
- [ ] UI tests with XCUITest
- [ ] Follows iOS coding standards

## Sources
- `/ref/docs/features/communications/direct_messaging.md`
- `/ref/docs/development/swift/coding-standards.md`
- `/ref/README.md` (tech stack)
