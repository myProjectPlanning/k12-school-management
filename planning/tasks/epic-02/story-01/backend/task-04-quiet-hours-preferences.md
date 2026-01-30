# Task: Quiet Hours and Preferences

## Tech Domain
backend

## Input
- Feature spec: `/ref/docs/features/notifications/push_notifications.md` (Quiet Hours section)
- `/ref/docs/features/notifications/notification_preferences.md`

## Output
Quiet hours and preference logic:
- `QuietHoursService` - check if current time is in quiet hours
- User preference model:
  - quiet_hours_start (TIME)
  - quiet_hours_end (TIME)
  - push_enabled per notification type
  - email_digest (IMMEDIATE, DAILY, WEEKLY, NEVER)
- Preference validation (start < end or overnight)
- Timezone handling (user's local timezone)
- Urgent notifications bypass quiet hours
- Preference persistence and caching (Redis)

## Validation
- [ ] Quiet hours calculated correctly
- [ ] Overnight quiet hours handled (10 PM - 7 AM)
- [ ] Urgent notifications bypass quiet hours
- [ ] Preferences cached in Redis (15 min TTL)
- [ ] User can customize quiet hours
- [ ] Preferences respected across all notification types
- [ ] Unit tests for time calculations

## Sources
- `/ref/docs/features/notifications/push_notifications.md` (Quiet Hours)
- `/ref/docs/features/notifications/notification_preferences.md`
