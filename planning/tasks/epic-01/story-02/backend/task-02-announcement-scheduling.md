# Task: Announcement Scheduling

## Tech Domain
backend

## Input
- Feature spec: `/ref/docs/features/communications/class_announcements.md` (Scheduling section)
- Quarkus Scheduling extension

## Output
Scheduled job for auto-publishing announcements:
- `@Scheduled` cron job running every minute
- Query for announcements where `published_at <= NOW` and `status = SCHEDULED`
- Update status to PUBLISHED
- Publish `communication.announcement.published` event to RabbitMQ
- Error handling and logging

## Validation
- [ ] Cron expression: `0 * * * * ?` (every minute)
- [ ] Only SCHEDULED announcements processed
- [ ] Transaction ensures status update + event publish
- [ ] Failed jobs logged and retried
- [ ] Integration test verifies scheduled execution
- [ ] Manual trigger endpoint for testing

## Sources
- `/ref/docs/features/communications/class_announcements.md`
- Quarkus Scheduling documentation
