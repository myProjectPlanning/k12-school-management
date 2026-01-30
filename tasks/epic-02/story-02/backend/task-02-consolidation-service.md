# Task: Notification Consolidation Service

## Tech Domain
backend

## Input
- Feature spec: `/ref/docs/features/notifications/push_notifications.md` (Consolidation section)

## Output
Notification consolidation logic in Notification Service:
- `NotificationConsolidator` - groups similar notifications
- Grouping key: user_id + notification_type + category
- Time window: 5 minutes (configurable)
- Consolidation strategies:
  - Count-based: "You have 3 new messages"
  - Summary-based: "5 announcements from school"
- Consolidated notification creation
- Individual notification tracking (for detail views)
- Integration with quiet hours (consolidated notifications respect quiet hours)
- Priority handling (URGENT notifications never consolidated)

## Validation
- [ ] Similar notifications grouped within 5 minutes
- [ ] Consolidated notification shows accurate count
- [ ] URGENT notifications never consolidated
- [ ] Users can drill down to see individual notifications
- [ ] Consolidation works across all notification types
- [ ] Time window configurable per notification type
- [ ] Unit tests for all consolidation scenarios
- [ ] Integration tests verify grouping logic

## Sources
- `/ref/docs/features/notifications/push_notifications.md`
- `/ref/docs/features/notifications/notification_preferences.md`
