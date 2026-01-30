# Task: Messaging Domain Logic

## Tech Domain
backend

## Input
- Feature spec: `/ref/docs/features/communications/direct_messaging.md`
- Gherkin scenarios: `/ref/shared/gherkin-features/communications/send_direct_message.feature`
- Architecture: Hexagonal architecture pattern

## Output
Domain logic layer for messaging in Communication Service:
- Message entity with value objects (MessageContent, MessageType, MessageStatus)
- Conversation entity with participant management
- MessageService with business rules:
  - Message size validation (max 5000 chars)
  - Attachment size validation (max 10MB per file, 5 files)
  - Teacher → Parent authorization (only for their students)
  - Conversation participant validation
- MessageRepository interface (Panache implementation)
- ConversationRepository interface
- Domain events: MessageCreatedEvent, MessageReadEvent

## Validation
- [ ] Domain entities follow hexagonal architecture
- [ ] Business rules enforced in domain layer
- [ ] Domain events published to RabbitMQ
- [ ] Unit tests for all business rules (70%+ coverage)
- [ ] Domain logic independent of infrastructure
- [ ] Message status flow: SENT → DELIVERED → READ
- [ ] Attachment validation: file types (PDF, JPG, PNG, DOC, DOCX)

## Sources
- `/ref/docs/features/communications/direct_messaging.md` (business rules)
- `/ref/shared/gherkin-features/communications/send_direct_message.feature` (scenarios)
- `/ref/docs/architecture/microservices.md` (hexagonal architecture)
