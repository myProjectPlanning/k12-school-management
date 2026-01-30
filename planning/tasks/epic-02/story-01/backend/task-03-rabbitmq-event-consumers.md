# Task: RabbitMQ Event Consumers

## Tech Domain
backend

## Input
- Event architecture: `/ref/docs/architecture/event-driven-architecture.md`
- Feature specs (event publishers)

## Output
RabbitMQ consumers in Notification Service:
- `MessageCreatedConsumer` - handles `communication.message.created`
- `AnnouncementPublishedConsumer` - handles `communication.announcement.published`
- `AttendanceMarkedConsumer` - handles `admin.attendance.marked`
- `SchoolAnnouncementPublishedConsumer` - handles `school.announcement.published`
- Queue binding configuration
- Message processing logic:
  - Get user preferences
  - Check quiet hours
  - Consolidate similar notifications
  - Send via FCM/APNs
- Dead Letter Queue handling
- Retry logic with exponential backoff

## Validation
- [ ] All consumers bound to correct queues
- [ ] Quiet hours respected (except URGENT)
- [ ] Notification consolidation works (grouping within 5 min)
- [ ] Failed messages routed to DLQ
- [ ] Idempotent processing (duplicate event handling)
- [ ] Integration tests verify consumer logic
- [ ] Monitoring: consumer lag, error rates

## Sources
- `/ref/docs/architecture/event-driven-architecture.md`
- `/ref/docs/features/notifications/push_notifications.md` (Event Bus Integration)
