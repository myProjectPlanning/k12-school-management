# Task: Authentication API

## Tech Domain
backend

## Input
- OpenAPI spec: `/ref/shared/api-contracts/identity-service.yaml`
- Feature spec: `/ref/docs/features/admin/user_management.md`
- Auth documentation: `/ref/docs/api/authentication.md`

## Output
RESTful API endpoints for authentication in Identity Service:
- `POST /api/v1/identity/auth/login` - Login (email/password)
- `POST /api/v1/identity/auth/refresh` - Refresh access token
- `POST /api/v1/identity/auth/logout` - Logout (invalidate tokens)
- `GET /api/v1/identity/auth/me` - Get current user

## Validation
- [ ] Password verified with bcrypt (salt rounds = 12)
- [ ] JWT tokens generated with claims: sub, tenant_id, role, permissions
- [ ] Access token expires in 15 minutes
- [ ] Refresh token expires in 7 days
- [ ] Account lockout after 5 failed attempts (30 min)
- [ ] Session timeout after 30 min inactivity
- [ ] Login attempt rate limiting (5 per 15 min)
- [ ] Audit logging for all auth events

## Sources
- `/ref/shared/api-contracts/identity-service.yaml`
- `/ref/docs/features/admin/user_management.md`
- `/ref/docs/api/authentication.md`
