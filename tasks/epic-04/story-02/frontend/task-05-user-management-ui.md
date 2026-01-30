# Task: User Management UI

## Tech Domain
frontend

## Input
- Feature spec: `/ref/docs/features/admin/user_management.md`
- React, TypeScript, Panda CSS, Radix UI

## Output
React components for user management in Web Admin Panel:
- `UserListPage` component (filterable by role, status)
- `UserCard` component (user preview with quick actions)
- `InviteUserDialog` component (invite form with role selector)
- `BulkImportDialog` component (CSV upload with drag-drop)
- `ImportSummary` component (show success/failure counts)
- `UserDetailsPage` component (view/edit user)
- `UserActivityLog` component (show user actions)
- `RoleSelector` component (single-select: ADMIN/TEACHER/STAFF/PARENT)
- `StudentSelector` component (for linking parents)
- `UserStatusToggle` component (activate/deactivate)
- TanStack Query integration for API calls
- Zustand store for state management

## Validation
- [ ] TypeScript with strict types
- [ ] User list filters by role and status
- [ ] Invite form validates email format
- [ ] CSV upload supports drag-drop
- [ ] Import summary shows detailed errors
- [ ] User details page shows all information
- [ ] Activity log paginated
- [ ] Parent linking works (student selector)
- [ ] Deactivation requires confirmation
- [ ] Only admins can access (authorization check)
- [ ] Responsive design
- [ ] WCAG 2.1 AA compliant
- [ ] Unit tests with Vitest
- [ ] E2E tests with Playwright

## Sources
- `/ref/docs/features/admin/user_management.md`
- `/ref/docs/development/typescript-react/coding-standards.md`
