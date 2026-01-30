# Story: User Lifecycle Management

## Outcome
School administrators can invite new users, assign roles, and manage accounts. Users receive invitation emails and activate their accounts. Admins can deactivate users and reset passwords. Bulk user import is supported via CSV.

## Scope

### Included
- Invite new users (send email with temporary password)
- Set user role (ADMIN, TEACHER, STAFF, PARENT)
- Account activation flow (user sets new password)
- Link parents to students (during invitation)
- Update user information
- Deactivate user accounts
- Reset user password
- Bulk user import via CSV (up to 100 users)
- View user list with filters (role, status)
- User activity logging

### Out of Scope
- User profile photos (Phase 2)
- User preferences (language, timezone) (Phase 2)
- User groups (Phase 3)
- Impersonation for support (Phase 2)
- User merge (duplicate accounts) (Phase 2)

## Test Reference
- `/ref/shared/gherkin-features/admin/user_management.feature`
  - Admin invites new teacher
  - New teacher activates account
  - Admin invites parent of existing student
  - Admin invites both parents for student
  - Admin bulk imports teachers
  - Admin updates user information
  - Admin deactivates user account
  - Admin resets user password
  - Admin assigns admin role to teacher
  - Cannot delete user with associated data
  - Admin views user activity log

## Release Condition
- [ ] Admin can invite teacher
- [ ] Admin can invite parent
- [ ] Invitation email is sent
- [ ] Temporary password is generated
- [ ] User can activate account
- [ ] User can set new password
- [ ] Admin can update user info
- [ ] Admin can deactivate user
- [ ] Admin can reset password
- [ ] Bulk import works (CSV)
- [ ] Import summary shows success/failure
- [ ] User list filters by role
- [ ] User activity is logged
- [ ] Deactivated users cannot login
- [ ] Cannot delete users with data (must deactivate)
- [ ] All users are filtered by tenant_id

## Sources

### Feature Documentation
- `/ref/docs/features/admin/user_management.md`

### API Endpoints
- `POST /api/v1/identity/users/invite` - Invite user
- `POST /api/v1/identity/users/{id}/activate` - Activate account
- `PATCH /api/v1/identity/users/{id}` - Update user
- `DELETE /api/v1/identity/users/{id}` - Deactivate user
- `POST /api/v1/identity/auth/reset-password` - Reset password
- `POST /api/v1/identity/users/import` - Bulk import CSV
- `GET /api/v1/identity/users` - List users (filterable)
- `GET /api/v1/identity/users/{id}/activity` - View activity log

### CSV Import Format
```csv
email,name,role,phone,student_enrollment_code
teacher1@school.com,Maria Silva,TEACHER,(11) 98765-4321,
parent1@email.com,João Santos,PARENT,(11) 98765-4322,2025-0001
```

### Invitation Flow
1. Admin creates user (status: PENDING_ACTIVATION)
2. System generates temporary password
3. System sends invitation email
4. User logs in with temporary password
5. User creates new password
6. User status changes to ACTIVE

### User Status Values
- PENDING_ACTIVATION: Invited, not yet activated
- ACTIVE: Can login
- SUSPENDED: Cannot login (temporarily disabled)

### Audit Log Tracked Actions
- User created
- User updated
- User deactivated
- Role changed
- Password reset
- Login (successful and failed)

### Validation
- Email must be unique across all tenants
- Temporary password expires in 7 days
- Role must be valid (ADMIN, TEACHER, STAFF, PARENT)
- For PARENT role, student_enrollment_code must be valid
- Bulk import limited to 100 users per file
