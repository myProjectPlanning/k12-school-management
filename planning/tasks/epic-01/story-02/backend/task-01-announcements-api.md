# Task: Announcements API Endpoints

## Tech Domain
backend

## Input
- OpenAPI spec: `/ref/shared/api-contracts/communication-service.yaml`
- Feature spec: `/ref/docs/features/communications/class_announcements.md`

## Output
RESTful API endpoints for announcements in Communication Service:
- `POST /api/v1/communications/announcements` - Create announcement
- `GET /api/v1/communications/announcements` - List announcements (filterable)
- `GET /api/v1/communications/announcements/{id}` - Get announcement
- `PATCH /api/v1/communications/announcements/{id}` - Update draft announcement only
- `DELETE /api/v1/communications/announcements/{id}` - Delete announcement
- `GET /api/v1/communications/announcements/{id}/analytics` - Get read receipt analytics

## Validation
- [ ] All endpoints in OpenAPI spec
- [ ] JWT authentication required
- [ ] Authorization: only assigned teachers can create class announcements
- [ ] Draft announcements can be edited
- [ ] Published announcements cannot be edited
- [ ] Rich text content sanitized (XSS prevention)
- [ ] Attachment validation (5 files, 20MB total)
- [ ] API response < 1 second

## Sources
- `/ref/shared/api-contracts/communication-service.yaml`
- `/ref/docs/features/communications/class_announcements.md`
