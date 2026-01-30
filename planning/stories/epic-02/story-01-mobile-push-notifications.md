# Story: Mobile Push Notifications

## Outcome
Users receive real-time push notifications on their mobile devices (Android and iOS) for messages, announcements, attendance, and system events. Users can register devices and manage notification preferences.

## Scope

### Included
- Register mobile devices (Android FCM + iOS APNs)
- Send push notifications for messages, announcements, attendance, system events
- Device token management (register, update, remove)
- Rich notifications (images, actions on Android/iOS)
- Notification preferences (enable/disable per type)
- Quiet hours enforcement (10 PM - 7 AM default)
- Failed notification retry (up to 3 attempts)
- Tenant-scoped notifications

### Out of Scope
- SMS notifications (Phase 2)
- Voice notifications (Phase 2)
- Notification categories customization (Phase 3)
- Notification snooze (Phase 3)
- Cross-device sync (Phase 3)

## Test Reference
- `/ref/shared/gherkin-features/notifications/push_notifications.feature` (referenced in docs)
  - Parent receives message notification
  - Teacher receives reply notification
  - User receives announcement notification
  - Parent receives absence notification
  - Quiet hours suppress non-urgent notifications
  - Urgent notification bypasses quiet hours
  - User registers device token
  - User updates device token
  - User removes device
  - User configures preferences

## Release Condition
- [ ] Users can register Android device (FCM token)
- [ ] Users can register iOS device (APNs token)
- [ ] Message notifications are sent within 5 seconds
- [ ] Announcement notifications respect priority levels
- [ ] Absence notifications are sent immediately
- [ ] Quiet hours suppress non-urgent notifications
- [ ] Urgent notifications bypass quiet hours
- [ ] Failed notifications are retried up to 3 times
- [ ] Users can enable/disable notification types
- [ ] Device tokens are stored securely
- [ ] All notifications are tenant-isolated

## Sources

### Feature Documentation
- `/ref/docs/features/notifications/push_notifications.md`

### API Endpoints
- `POST /api/v1/notifications/register-device` - Register device
- `PATCH /api/v1/notifications/devices/{id}` - Update device
- `DELETE /api/v1/notifications/devices/{id}` - Remove device
- `GET /api/v1/notifications` - List notifications
- `PATCH /api/v1/notifications/{id}/read` - Mark as read
- `POST /api/v1/notifications/mark-all-read` - Mark all as read
- `GET /api/v1/notifications/preferences` - Get preferences
- `PATCH /api/v1/notifications/preferences` - Update preferences

### Events Consumed
- `communication.message.created` → Send notification to recipient
- `communication.announcement.published` → Send to target audience
- `admin.attendance.marked` → Send if status == ABSENT
- `school.announcement.published` → Send to all users

### Database Schema
- `notifications` table (id, tenant_id, user_id, type, title, content, priority, status, channel, sent_at)
- `notification_devices` table (id, user_id, device_token, platform, enabled)
- `notification_preferences` table (id, user_id, notification_type, push_enabled, quiet_hours_start, quiet_hours_end)

### External Services
- Firebase Cloud Messaging (FCM) for Android
- Apple Push Notification Service (APNs) for iOS
