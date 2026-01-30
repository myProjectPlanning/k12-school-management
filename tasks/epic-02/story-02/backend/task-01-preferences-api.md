# Task: Notification Preferences API

## Tech Domain
backend

## Input
- Feature spec: `/ref/docs/features/notifications/notification_preferences.md`
- OpenAPI spec: `/ref/shared/api-contracts/notification-service.yaml`

## Output
RESTful API endpoints for notification preferences:
- `GET /api/v1/notifications/preferences` - Get user preferences (all types)
- `PATCH /api/v1/notifications/preferences` - Update preferences (partial updates supported)
- `POST /api/v1/notifications/preferences/reset` - Reset to defaults
- `GET /api/v1/notifications/preferences/{type}` - Get preference for specific type
- `PATCH /api/v1/notifications/preferences/{type}` - Update specific preference type

## Validation
- [ ] All endpoints documented in OpenAPI spec
- [ ] JWT authentication required
- [ ] Users can only access their own preferences
- [ ] Preference types validated (MESSAGE, ANNOUNCEMENT, ATTENDANCE, SYSTEM)
- [ ] Email digest values validated (IMMEDIATE, DAILY, WEEKLY, NEVER)
- [ ] Quiet hours validated (start < end or overnight)
- [ ] Preferences cached in Redis (15 min TTL)
- [ ] API response < 500ms

## Sources
- `/ref/docs/features/notifications/notification_preferences.md`
- `/ref/shared/api-contracts/notification-service.yaml`
