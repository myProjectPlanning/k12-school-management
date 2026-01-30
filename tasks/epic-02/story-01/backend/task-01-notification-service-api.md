# Task: Notification Service API

## Tech Domain
backend

## Input
- OpenAPI spec: `/ref/shared/api-contracts/notification-service.yaml`
- Feature spec: `/ref/docs/features/notifications/push_notifications.md`

## Output
RESTful API endpoints for Notification Service:
- `POST /api/v1/notifications/register-device` - Register mobile device
- `PATCH /api/v1/notifications/devices/{id}` - Update device token
- `DELETE /api/v1/notifications/devices/{id}` - Remove device
- `GET /api/v1/notifications` - List user notifications
- `PATCH /api/v1/notifications/{id}/read` - Mark as read
- `POST /api/v1/notifications/mark-all-read` - Mark all as read
- `GET /api/v1/notifications/preferences` - Get preferences
- `PATCH /api/v1/notifications/preferences` - Update preferences

## Validation
- [ ] All endpoints in OpenAPI spec
- [ ] JWT authentication required
- [ ] Device registration validates platform (ANDROID/iOS)
- [ ] Device token uniqueness enforced
- [ ] Preferences persisted per user
- [ ] API response < 500ms

## Sources
- `/ref/shared/api-contracts/notification-service.yaml`
- `/ref/docs/features/notifications/push_notifications.md`
