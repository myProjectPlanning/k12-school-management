# Story: School-Wide Announcements

## Outcome
School administrators can send announcements to all users (teachers, staff, parents) in the school. Supports targeted announcements by role (e.g., only teachers, only parents) and priority levels for urgent communications.

## Scope

### Included
- Create school-wide announcements
- Target by role: ALL_USERS, TEACHERS, STAFF, PARENTS
- Priority levels: NORMAL, IMPORTANT, URGENT
- Rich text content
- Schedule for future publication
- Optional expiration date
- File attachments
- Announcement analytics (delivery, read rates)

### Out of Scope
- Target by specific classes (use class announcements instead)
- Target by individual users
- Announcement approval workflow (Phase 2)
- Multi-school announcements (platform-only feature)

## Test Reference
- `/ref/shared/gherkin-features/communications/announcement_management.feature`
  - Admin creates school-wide announcement
  - Admin targets announcement by role
  - Admin sets priority to URGENT
  - All targeted users receive announcement
  - Non-targeted users do not receive announcement
  - Urgent announcements bypass quiet hours
  - Admin views announcement analytics
  - Admin schedules announcement for future

## Release Condition
- [ ] Admin can create school-wide announcement
- [ ] Targeting by role works correctly
- [ ] All targeted users receive announcement
- [ ] Non-targeted users do not receive announcement
- [ ] Urgent announcements bypass quiet hours
- [ ] Scheduled announcements publish automatically
- [ ] Analytics show delivery and read rates
- [ ] Only admins can create school announcements
- [ ] Content is sanitized (XSS prevention)

## Sources

### Feature Documentation
- `/ref/docs/features/communications/school_announcements.md`

### API Endpoints
- `POST /api/v1/schools/{school_id}/announcements` - Create school announcement
- `GET /api/v1/schools/{school_id}/announcements` - List school announcements
- `PATCH /api/v1/schools/{school_id}/announcements/{id}` - Update announcement
- `GET /api/v1/schools/{school_id}/announcements/{id}/analytics` - Get analytics

### Events
- `school.announcement.published` → Notification Service sends to target audience
- Uses same `communication.announcement.published` event pattern

### Database Schema
- Shared `announcements` table with `school_id` and broader `target_audience`
- Distinguished by `type` field: CLASS vs SCHOOL

### Authorization
- Required role: ADMIN
- TEACHER/STAFF/PARENT cannot create school announcements
