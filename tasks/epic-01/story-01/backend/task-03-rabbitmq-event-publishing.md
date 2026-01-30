# Task: RabbitMQ Event Publishing

## Tech Domain
backend

## Input
- Event-driven architecture: `/ref/docs/architecture/event-driven-architecture.md`
- Feature spec: `/ref/docs/features/communications/direct_messaging.md` (Events section)
- RabbitMQ configuration in Quarkus

## Output
Event publishing integration in Communication Service:
- RabbitMQ producer configuration (Quarkus RabbitMQ extension)
- Event publishing for:
  - `communication.message.created` (when message created)
  - `communication.message.updated` (when message status changes)
  - `communication.conversation.created` (when conversation created)
- Event message format (JSON with event metadata)
- Error handling and DLQ (Dead Letter Queue)
- Event idempotency (deduplication)

## Validation
- [ ] Events published to correct exchanges
- [ ] Event format consistent across services
- [ ] Failed events routed to DLQ
- [ ] Idempotency keys prevent duplicate events
- [ ] Integration tests verify event publishing
- [ ] Monitoring: event publishing success rate
- [ ] Event contains: event_id, timestamp, tenant_id, payload

## Sources
- `/ref/docs/architecture/event-driven-architecture.md` (event patterns)
- `/ref/docs/features/communications/direct_messaging.md` (event definitions)
- `/ref/docs/plans/2025-01-30-k12-school-management-design.md` (RabbitMQ setup)
