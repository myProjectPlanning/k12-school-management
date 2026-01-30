# Task: Announcements UI Components

## Tech Domain
frontend

## Input
- Feature spec: `/ref/docs/features/communications/class_announcements.md`
- React, TypeScript, Panda CSS, Radix UI

## Output
React components for class announcements in Web Admin Panel:
- `AnnouncementList` component (filterable by status, priority)
- `AnnouncementCard` component (announcement preview)
- `AnnouncementComposer` component (rich text editor)
- `AnnouncementScheduler` component (date/time picker)
- `PrioritySelector` component (NORMAL/IMPORTANT/URGENT)
- `ClassSelector` component (multi-select for classes)
- `FileUploader` component (attachments)
- `AnnouncementAnalytics` component (read receipts, engagement)
- TanStack Query integration
- Zustand store for state

## Validation
- [ ] TypeScript with strict types
- [ ] Rich text editor (e.g., TipTap or similar)
- [ ] File upload with validation (5 files, 20MB)
- [ ] Date/time picker for scheduling
- [ ] Analytics dashboard with charts
- [ ] Responsive design
- [ ] WCAG 2.1 AA compliant
- [ ] Unit tests with Vitest
- [ ] E2E tests with Playwright

## Sources
- `/ref/docs/features/communications/class_announcements.md`
- `/ref/docs/development/typescript-react/coding-standards.md`
