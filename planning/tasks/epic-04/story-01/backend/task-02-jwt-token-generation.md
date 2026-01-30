# Task: JWT Token Generation and Validation

## Tech Domain
backend

## Input
- Feature spec: `/ref/docs/features/admin/user_management.md`
- Quarkus SmallRye JWT extension

## Output
JWT token service in Identity Service:
- `TokenService` - generate access and refresh tokens
- `TokenValidator` - validate JWT tokens
- JWT claims:
  - sub: user_id
  - tenant_id: school UUID
  - role: ADMIN/TEACHER/STAFF/PARENT
  - permissions: array of strings
  - exp: expiration timestamp
- Token signing with RS256 (private/public key)
- Token validation on API calls (HTTP filter)
- Token refresh flow
- Token blacklist for logout (Redis)

## Validation
- [ ] Tokens signed with RS256
- [ ] All required claims present
- [ ] Token validation checks signature and expiration
- [ ] Refresh token generates new access token
- [ ] Logout adds token to blacklist (Redis)
- [ ] Blacklist TTL = token expiration time
- [ ] Unit tests for token generation/validation
- [ ] Integration tests for auth flow

## Sources
- `/ref/docs/features/admin/user_management.md`
- `/ref/docs/api/authentication.md`
- Quarkus SmallRye JWT documentation
