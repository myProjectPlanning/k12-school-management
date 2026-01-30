# Task: User Invitation API

## Tech Domain
backend

## Input
- Feature spec: `/ref/docs/features/admin/user_management.md` (User Stories section)
- OpenAPI spec: `/ref/shared/api-contracts/identity-service.yaml`
- Gherkin scenarios: `/ref/shared/gherkin-features/admin/user_management.feature`

## Output
RESTful API endpoints for user invitation and lifecycle:
- `POST /api/v1/identity/users/invite` - Invite new user
- `POST /api/v1/identity/users/{id}/activate` - Activate account (set password)
- `PATCH /api/v1/identity/users/{id}` - Update user information
- `DELETE /api/v1/identity/users/{id}` - Deactivate user (soft delete)
- `POST /api/v1/identity/auth/reset-password` - Reset password (admin initiated)
- `POST /api/v1/identity/users/import` - Bulk import users via CSV
- `GET /api/v1/identity/users` - List users (filterable by role, status)
- `GET /api/v1/identity/users/{id}/activity` - Get user activity log

## Validation
- [ ] All endpoints documented in OpenAPI spec
- [ ] JWT authentication required
- [ ] Authorization: only ADMIN can invite/import/deactivate
- [ ] Invitation generates temporary password
- [ ] Invitation email sent via email service
- [ ] Temporary password expires in 7 days
- [ ] Account activation sets new password
- [ ] Bulk import validates CSV format
- [ ] Bulk import limited to 100 users
- [ ] Import summary shows success/failure counts
- [ ] Deactivation revokes all active sessions
- [ ] Deactivation does NOT delete user data
- [ ] All data filtered by tenant_id

## Sources
- `/ref/docs/features/admin/user_management.md`
- `/ref/shared/api-contracts/identity-service.yaml`
- `/ref/shared/gherkin-features/admin/user_management.feature`
