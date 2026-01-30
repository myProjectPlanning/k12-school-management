# Task: School Announcements API

## Tech Domain
backend

## Input
- Feature spec: `/ref/docs/features/communications/school_announcements.md`
- OpenAPI spec: `/ref/shared/api-contracts/school-service.yaml` (or communication-service)

## Output
RESTful API endpoints for school-wide announcements:
- `POST /api/v1/schools/{school_id}/announcements` - Create school announcement
- `GET /api/v1/schools/{school_id}/announcements` - List school announcements (filterable)
- `GET /api/v1/schools/{school_id}/announcements/{id}` - Get announcement
- `PATCH /api/v1/schools/{school_id}/announcements/{id}` - Update announcement (draft only)
- `DELETE /api/v1/schools/{school_id}/announcements/{id}` - Delete announcement
- `GET /api/v1/schools/{school_id}/announcements/{id}/analytics` - Get analytics (delivery, read rates)

## Validation
- [ ] All endpoints documented in OpenAPI spec
- [ ] JWT authentication required
- [ ] Authorization: only SCHOOL_ADMIN or PLATFORM_ADMIN can create
- [ ] Role-based targeting works (ALL_USERS, TEACHERS, STAFF, PARENTS)
- [ ] Non-targeted users cannot access restricted announcements
- [ ] Draft announcements can be edited
- [ ] Published announcements cannot be edited
- [ ] Urgent announcements bypass quiet hours
- [ ] API response < 1 second

## Sources
- `/ref/docs/features/communications/school_announcements.md`
- `/ref/shared/api-contracts/school-service.yaml`
- `/ref/shared/api-contracts/communication-service.yaml`
