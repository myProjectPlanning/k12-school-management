# Story: Class Announcements

## Outcome
Teachers can send announcements to all parents in their class at once. Parents receive announcements and can view announcement history. Teachers can schedule announcements for future publication and set priority levels.

## Scope

### Included
- Create announcements targeting entire class
- Rich text content (basic formatting: bold, links, lists)
- Priority levels: NORMAL, IMPORTANT, URGENT
- Schedule announcements for future publication
- Optional expiration date
- File attachments (up to 5 files, 20MB total)
- Announcement history view
- Read receipt tracking (how many parents read)

### Out of Scope
- Announcement templates (Phase 2)
- Polls/surveys in announcements (Phase 2)
- RSVP/confirmation requests (Phase 2)
- Multi-class announcements (Phase 2)
- Recurring announcements (Phase 2)
- Announcement comments/threads (Phase 2)

## Test Reference
- `/ref/shared/gherkin-features/communications/class_announcements.feature`
  - Teacher creates announcement for class
  - Teacher sets priority levels
  - Teacher schedules announcement
  - Teacher sets expiration date
  - Rich text formatting works
  - Attachments are supported
  - Announcement analytics (read receipts)
  - Urgent announcements bypass quiet hours
  - Expired announcements are archived

## Release Condition
- [ ] Teacher can create class announcement
- [ ] All parents in class receive announcement
- [ ] Priority levels trigger appropriate notifications
- [ ] Scheduled announcements publish automatically
- [ ] Expired announcements move to archive
- [ ] Rich text formatting renders correctly
- [ ] Attachments upload successfully
- [ ] Read receipts track parent views
- [ ] Urgent notifications bypass quiet hours
- [ ] Only assigned teachers can create announcements

## Sources

### Feature Documentation
- `/ref/docs/features/communications/class_announcements.md`

### API Endpoints
- `POST /api/v1/communications/announcements` - Create announcement
- `GET /api/v1/communications/announcements` - List announcements
- `GET /api/v1/communications/announcements/{id}` - Get announcement
- `PATCH /api/v1/communications/announcements/{id}` - Update draft
- `DELETE /api/v1/communications/announcements/{id}` - Delete announcement

### Events
- `communication.announcement.published` → Triggers notifications
- `communication.announcement.expired` → Archives announcement

### Database Schema
- `announcements` table (id, tenant_id, school_id, author_id, title, content, priority, target_audience, published_at, expires_at, status)

### Scheduled Job
- Cron: `0 * * * * ?` (every minute) - Publish scheduled announcements
