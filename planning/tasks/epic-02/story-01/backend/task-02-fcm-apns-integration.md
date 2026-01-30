# Task: FCM and APNs Integration

## Tech Domain
backend

## Input
- Feature spec: `/ref/docs/features/notifications/push_notifications.md` (Push Notification Providers section)
- FCM and APNs documentation

## Output
Push notification providers in Notification Service:
- `FcmNotifier` class for Firebase Cloud Messaging (Android)
- `ApnsNotifier` class for Apple Push Notification Service (iOS)
- Configuration via Quarkus config properties
- Error handling and retry logic
- Rich notification support (images, actions)
- Badge count support for iOS
- Sound customization based on priority

## Validation
- [ ] FCM project-id and private-key configured
- [ ] APNs key-id, team-id, private-key configured
- [ ] Notifications sent successfully to FCM
- [ ] Notifications sent successfully to APNs
- [ ] Rich notifications with images work
- [ ] Notification sounds vary by priority
- [ ] Failed notifications retried up to 3 times
- [ ] Integration tests with FCM/APNs test endpoints
- [ ] Error logging for failed sends

## Sources
- `/ref/docs/features/notifications/push_notifications.md`
- Firebase Cloud Messaging documentation
- Apple Push Notification Service documentation
