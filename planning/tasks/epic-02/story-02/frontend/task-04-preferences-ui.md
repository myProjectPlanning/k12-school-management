# Task: Notification Preferences UI

## Tech Domain
frontend

## Input
- Feature spec: `/ref/docs/features/notifications/notification_preferences.md`
- React, TypeScript, Panda CSS, Radix UI

## Output
React components for notification preferences in Web Admin Panel:
- `NotificationPreferencesPage` component (main settings page)
- `NotificationTypeToggle` component (enable/disable per type)
- `QuietHoursSelector` component (time range picker)
- `EmailDigestSelector` component (IMMEDIATE/DAILY/WEEKLY/NEVER)
- `SoundSelector` component (mobile apps only)
- `PreferenceSummary` component (show current settings)
- TanStack Query integration for API calls
- Zustand store for preference state

## Validation
- [ ] TypeScript with strict types
- [ ] Each notification type has toggle switch
- [ ] Quiet hours displayed as time range picker
- [ ] Email digest shown as radio buttons or dropdown
- [ ] Changes persist immediately (optimistic updates)
- [ ] Validation errors shown (e.g., invalid time range)
- [ ] Responsive design (mobile, tablet, desktop)
- [ ] Accessible form controls (WCAG 2.1 AA)
- [ ] Unit tests with Vitest
- [ ] E2E tests with Playwright

## Sources
- `/ref/docs/features/notifications/notification_preferences.md`
- `/ref/docs/development/typescript-react/coding-standards.md`
