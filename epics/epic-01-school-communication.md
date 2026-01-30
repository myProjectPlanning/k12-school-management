# Epic: School Communication

## Value
Enables seamless, real-time communication between teachers and parents, reducing communication barriers and improving parent engagement in their children's education. Schools can replace fragmented communication channels (WhatsApp groups, email threads, paper notes) with a unified, trackable platform.

## Primary Capability
Establishes a multi-channel communication infrastructure supporting direct messaging, class announcements, and school-wide notifications with real-time delivery and read receipts.

## Depends On
- **Epic 04: User & Identity Management** (authentication and user identification)
- **Epic 05: School Administration** (school configuration and multitenancy)

## Enables
- **Epic 03: Student Administration** (attendance notifications to parents)
- **Epic 02: Notification System** (notification delivery for messages and announcements)
- Future: Financial notifications (payment reminders)
- Future: Academic notifications (grade updates, progress reports)

## Success Metric
- **Week 1**: 70%+ of teachers send at least one message
- **Week 4**: 80%+ of parents have read at least one message
- **Month 3**: Average message delivery time < 5 seconds
- **Month 3**: 90%+ message read rate for announcements

## Exit Criteria
- [ ] Teachers can send direct messages to parents
- [ ] Parents can reply to teacher messages
- [ ] Teachers can create class announcements
- [ ] Parents receive push notifications for new messages
- [ ] Message read receipts are tracked
- [ ] File attachments up to 10MB are supported
- [ ] Conversation history is searchable
- [ ] Rich text formatting works in announcements
- [ ] Priority levels (normal/important/urgent) function correctly
- [ ] All communication is tenant-isolated

## Iterations

### Foundation
- Direct messaging (teacher ↔ parent)
- Basic conversation management
- Message persistence and retrieval

### Minimal
- Class announcements with priority levels
- Push notifications for new messages
- Message read receipts
- File attachments (PDF, images)

### Expansion
- School-wide announcements
- Message search and filtering
- Rich text formatting
- Announcement scheduling

### Hardening
- Message analytics (delivery rates, read rates)
- Attachment virus scanning
- Message moderation tools
- Advanced notification preferences

## Sources

### Feature Documentation
- `/ref/docs/features/communications/direct_messaging.md`
- `/ref/docs/features/communications/class_announcements.md`
- `/ref/docs/features/communications/school_announcements.md`

### Gherkin Scenarios
- `/ref/shared/gherkin-features/communications/send_direct_message.feature`
- `/ref/shared/gherkin-features/communications/class_announcements.feature`
- `/ref/shared/gherkin-features/communications/announcement_management.feature`

### API Contracts
- `/ref/shared/api-contracts/communication-service.yaml`

### Architecture
- `/ref/docs/architecture/system-overview.md` (Communication Service)
- `/ref/docs/architecture/event-driven-architecture.md` (RabbitMQ events)
- `/ref/docs/architecture/microservices.md` (service boundaries)
