# Task: Email Digest Service

## Tech Domain
backend

## Input
- Feature spec: `/ref/docs/features/notifications/email_notifications.md`
- Feature spec: `/ref/docs/features/notifications/notification_preferences.md`

## Output
Email digest service in Notification Service:
- `EmailDigestScheduler` - scheduled job for digest generation
- Digest frequencies: IMMEDIATE, DAILY, WEEKLY
- Daily digest job: runs at 6 PM user timezone
- Weekly digest job: runs at 6 PM Friday user timezone
- Digest email templates:
  - Summary of all notifications for period
  - Grouped by type (messages, announcements, attendance)
  - HTML email with responsive design
  - Plain text fallback
- Email service integration (SMTP or API)
- User timezone handling
- Digest content caching (pre-generate for performance)

## Validation
- [ ] Daily digest sent at 6 PM user timezone
- [ ] Weekly digest sent Friday 6 PM user timezone
- [ ] IMMEDIATE still sends email immediately (not digest)
- [ ] Digest includes all notifications for period
- [ ] Email templates responsive and accessible
- [ ] Unsubscribe link in every email
- [ ] Failed sends logged and retried
- [ ] Integration tests verify digest content
- [ ] Email preview for testing

## Sources
- `/ref/docs/features/notifications/email_notifications.md`
- `/ref/docs/features/notifications/notification_preferences.md`
