# Task: Messaging UI Components

## Tech Domain
frontend

## Input
- Feature spec: `/ref/docs/features/communications/direct_messaging.md`
- Design requirements (not specified, assume responsive React components)
- Tech stack: React 18/19, TypeScript, TanStack Router, Panda CSS, Radix UI

## Output
React components for messaging in Web Admin Panel:
- `ConversationList` component (list of user's conversations)
- `ConversationItem` component (single conversation preview)
- `MessageThread` component (messages in conversation)
- `MessageBubble` component (individual message with read receipt)
- `MessageComposer` component (compose new message)
- `FileUpload` component (attach files with validation)
- `MessageSearch` component (search conversations)
- Routes and navigation setup (TanStack Router)
- TanStack Query integration for API calls
- Zustand store for message state

## Validation
- [ ] All components TypeScript with strict types
- [ ] Responsive design (mobile, tablet, desktop)
- [ ] Accessibility: WCAG 2.1 AA compliant
- [ ] Panda CSS for styling (Radix UI primitives)
- [ ] File upload validation (size, type, count)
- [ ] Real-time message updates (polling or SSE)
- [ ] Read receipt indicators visible
- [ ] Message status icons (sent, delivered, read)
- [ ] Unit tests with Vitest + React Testing Library
- [ ] E2E tests with Playwright
- [ ] Components follow design system

## Sources
- `/ref/docs/features/communications/direct_messaging.md` (UI requirements)
- `/ref/docs/development/typescript-react/coding-standards.md` (React standards)
- `/ref/docs/development/testing-guide.md` (testing standards)
