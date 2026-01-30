# Story: Notification Preferences and Consolidation

## Outcome
Users can customize how and when they receive notifications. System consolidates similar notifications to prevent spam and respects quiet hours. Users can choose between immediate, daily digest, or weekly digest email delivery.

## Scope

### Included
- Enable/disable notifications by type (messages, announcements, attendance, system)
- Configure quiet hours (10 PM - 7 AM default, customizable)
- Email digest options (immediate, daily, weekly, never)
- Notification consolidation (group similar within 5 minutes)
- Per-channel preferences (push vs email)
- Sound and vibration settings (mobile apps)
- Preference persistence

### Out of Scope
- Custom notification sounds per category (Phase 2)
- Notification priority levels per user (Phase 2)
- Notification channels (customizable per type) (Phase 3)
- Smart notification scheduling (AI-driven) (Phase 3)

## Test Reference
- Tests embedded in `/ref/docs/features/notifications/push_notifications.md`
  - User configures quiet hours
  - User enables/disables message notifications
  - User selects daily digest for attendance
  - System consolidates 3 message notifications into 1
  - System respects quiet hours for non-urgent notifications
  - User receives daily digest at 6 PM

## Release Condition
- [ ] Users can enable/disable each notification type
- [ ] Quiet hours suppress non-urgent notifications
- [ ] Urgent notifications bypass quiet hours
- [ ] Email digest works (immediate, daily, weekly)
- [ ] Similar notifications are consolidated within 5 minutes
- [ ] Preferences are persisted and respected
- [ ] Users can customize quiet hours window
- [ ] Consolidated notification shows count ("You have 3 new messages")
- [ ] Email digest includes all notifications for period
- [ ] Preferences are synced across devices

## Sources

### Feature Documentation
- `/ref/docs/features/notifications/notification_preferences.md`
- `/ref/docs/features/notifications/push_notifications.md` (Quiet Hours, Consolidation sections)

### API Endpoints
- `GET /api/v1/notifications/preferences` - Get user preferences
- `PATCH /api/v1/notifications/preferences` - Update preferences

### Preference Structure
```json
{
  "notificationType": "MESSAGE",
  "pushEnabled": true,
  "emailEnabled": true,
  "emailDigest": "IMMEDIATE", // or "DAILY", "WEEKLY", "NEVER"
  "quietHoursStart": "22:00",
  "quietHoursEnd": "07:00"
}
```

### Consolidation Logic
- Group by: user_id + notification_type + category
- Time window: 5 minutes
- Example: 3 new messages → "You have 3 new messages"

### Quiet Hours Logic
- Check current time against user's quiet hours range
- Bypass for URGENT priority notifications
- Timezone: User's local timezone
