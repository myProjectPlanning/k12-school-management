# Task: Role-Based Targeting Logic

## Tech Domain
backend

## Input
- Feature spec: `/ref/docs/features/communications/school_announcements.md`
- User roles: ADMIN, TEACHER, STAFF, PARENT

## Output
Role-based targeting service for school announcements:
- `TargetAudienceResolver` - determines which users should receive announcement
- Support for target types:
  - ALL_USERS: Everyone in school
  - TEACHERS: Only users with TEACHER role
  - STAFF: Only users with STAFF role
  - PARENTS: Only users with PARENT role
- Query optimization (batch role lookups)
- Integration with notification service (publishes to correct queue)
- Analytics tracking (total recipients, delivered, read)

## Validation
- [ ] Targeting correctly filters users by role
- [ ] ALL_USERS includes all roles
- [ ] Multiple role targeting supported (e.g., TEACHERS + STAFF)
- [ ] Targeting efficient for large schools (1000+ users)
- [ ] Analytics accurately track delivery per role
- [ ] Unit tests for all role combinations
- [ ] Integration tests verify notification delivery

## Sources
- `/ref/docs/features/communications/school_announcements.md`
- `/ref/docs/features/admin/user_management.md` (role definitions)
