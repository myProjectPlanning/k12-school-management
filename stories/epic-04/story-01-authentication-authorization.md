# Story: Authentication and Authorization

## Outcome
Users can log in securely with email and password. System issues JWT tokens containing user identity, role, and permissions. API endpoints validate tokens and enforce role-based access control. Sessions timeout after 30 minutes of inactivity.

## Scope

### Included
- User login with email/password
- JWT token generation (access + refresh)
- Token validation on API calls
- Role-based authorization (ADMIN, TEACHER, STAFF, PARENT)
- Permission checks per endpoint
- Session timeout (30 min inactivity)
- Token refresh flow
- Logout (invalidate tokens)
- Account lockout after 5 failed attempts (30 min)
- Password requirements enforced

### Out of Scope
- Two-factor authentication (Phase 2)
- Single sign-on (Phase 2)
- Passwordless authentication (Phase 2)
- Social login (Google, Microsoft) (Phase 2)
- Biometric authentication (mobile-only, Phase 2)

## Test Reference
- `/ref/shared/gherkin-features/admin/user_management.feature` (login scenarios)
  - User logs in with correct credentials
  - User cannot log in with wrong password
  - Account locked after 5 failed attempts
  - User logs out
  - Token expires after 30 min inactivity
  - User refreshes token
  - Admin accesses admin-only endpoint
  - Teacher cannot access admin-only endpoint

## Release Condition
- [ ] User can log in with email/password
- [ ] JWT token is returned on successful login
- [ ] Token contains user_id, tenant_id, role, permissions
- [ ] Token is validated on API calls
- [ ] Unauthorized requests return 401
- [ ] Forbidden requests return 403
- [ ] Session expires after 30 min inactivity
- [ ] User can refresh token
- [ ] User can logout
- [ ] Account locks after 5 failed attempts
- [ ] Password meets requirements (8+ chars, mixed case, number)
- [ ] All user data is filtered by tenant_id

## Sources

### Feature Documentation
- `/ref/docs/features/admin/user_management.md` (Authentication section)
- `/ref/docs/api/authentication.md`

### API Endpoints
- `POST /api/v1/identity/auth/login` - Login
- `POST /api/v1/identity/auth/refresh` - Refresh token
- `POST /api/v1/identity/auth/logout` - Logout
- `GET /api/v1/identity/auth/me` - Get current user

### JWT Token Structure
```json
{
  "sub": "user-uuid",
  "tenant_id": "tenant-uuid",
  "role": "TEACHER",
  "permissions": ["messages:send", "attendance:mark"],
  "exp": 1234567890
}
```

### Password Requirements
- Minimum 8 characters
- At least one uppercase letter
- At least one lowercase letter
- At least one number
- Special character recommended
- Cannot reuse last 5 passwords

### Security Measures
- Password hashing: bcrypt with salt rounds = 12
- Token expiration: 15 minutes (access token)
- Refresh token: 7 days
- Account lockout: 5 failed attempts = 30 min lockout
- Session timeout: 30 min inactivity

### Role Permissions Matrix
- ADMIN: Full access
- TEACHER: messages:send, attendance:mark (own class), students:manage (own class)
- STAFF: Limited admin access
- PARENT: messages:send, students:view (own children)
