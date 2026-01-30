# Task: Teacher Messaging Android

## Tech Domain
mobile-android

## Input
- Feature spec: `/ref/docs/features/communications/direct_messaging.md`
- Tech stack: Kotlin, Jetpack Compose, Hilt, Room, Retrofit, WorkManager

## Output
Android Teacher App messaging screens:
- `ConversationListScreen` (Jetpack Compose)
- `MessageThreadScreen` (Chat UI)
- `MessageComposer` (with attachment support)
- `ConversationRepository` (Retrofit API calls)
- `MessageDao` (Room database for local cache)
- `FcmService` (Firebase Cloud Messaging for push notifications)
- ViewModels with business logic
- Navigation (Compose Navigation)
- Offline support (Room sync when online)

## Validation
- [ ] Kotlin code follows Coroutines + Flow patterns
- [ ] Jetpack Compose UI with Material 3 design
- [ ] Hilt dependency injection
- [ ] Room database for offline message cache
- [ ] Retrofit for API calls
- [ ] WorkManager for background sync
- [ ] FCM token registration and handling
- [ ] Unit tests with JUnit + Mockito
- [ ] UI tests with Compose Testing
- [ ] Follows Android coding standards

## Sources
- `/ref/docs/features/communications/direct_messaging.md`
- `/ref/docs/development/kotlin/coding-standards.md`
- `/ref/README.md` (tech stack)
