# Task: School Announcements UI (Admin)

## Tech Domain
frontend

## Input
- Feature spec: `/ref/docs/features/communications/school_announcements.md`
- React, TypeScript, Panda CSS, Radix UI

## Output
React components for school announcements in Web Admin Panel:
- `SchoolAnnouncementList` component (filterable by status, priority, target role)
- `SchoolAnnouncementCard` component (announcement preview with targeting info)
- `SchoolAnnouncementComposer` component (rich text editor)
- `RoleTargetSelector` component (multi-select: ALL_USERS, TEACHERS, STAFF, PARENTS)
- `PrioritySelector` component (NORMAL/IMPORTANT/URGENT)
- `ScheduleAnnouncementDialog` component (date/time picker)
- `FileUploader` component (attachments)
- `SchoolAnnouncementAnalytics` component (delivery rates, read rates per role)
- TanStack Query integration for API calls
- Zustand store for state management

## Validation
- [ ] TypeScript with strict types
- [ ] Role selector shows counts per role
- [ ] Rich text editor integrates (TipTap or similar)
- [ ] Analytics dashboard with charts per role
- [ ] File upload validation (5 files, 20MB)
- [ ] Responsive design
- [ ] WCAG 2.1 AA compliant
- [ ] Only admins can access (authorization check)
- [ ] Unit tests with Vitest
- [ ] E2E tests with Playwright

## Sources
- `/ref/docs/features/communications/school_announcements.md`
- `/ref/docs/development/typescript-react/coding-standards.md`
