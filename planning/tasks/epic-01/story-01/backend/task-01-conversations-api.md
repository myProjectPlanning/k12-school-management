# Task: Conversations API Endpoints

## Tech Domain
backend

## Input
- OpenAPI spec: `/ref/shared/api-contracts/communication-service.yaml`
- Feature spec: `/ref/docs/features/communications/direct_messaging.md`
- Database schema: conversations, messages, message_attachments, message_receipts

## Output
RESTful API endpoints for conversation management in Communication Service (Quarkus):
- `POST /api/v1/communications/conversations` - Create new conversation
- `GET /api/v1/communications/conversations` - List user's conversations
- `GET /api/v1/communications/conversations/{id}` - Get conversation details
- `GET /api/v1/communications/conversations/{id}/messages` - Get conversation messages (paginated)
- `POST /api/v1/communications/conversations/{id}/messages` - Send message
- `POST /api/v1/communications/messages/{id}/read` - Mark message as read
- `GET /api/v1/communications/conversations/search?q={query}` - Search conversations

## Validation
- [ ] All endpoints documented in OpenAPI spec
- [ ] JWT authentication required on all endpoints
- [ ] tenant_id filtering enforced on all queries
- [ ] Request validation (message content max 5000 chars)
- [ ] Authorization checks (teachers can only message their students' parents)
- [ ] Unit tests for all endpoints (QuarkusTest)
- [ ] Integration tests with Testcontainers
- [ ] API responses < 500ms (p95)

## Sources
- `/ref/shared/api-contracts/communication-service.yaml` (endpoint definitions)
- `/ref/docs/features/communications/direct_messaging.md` (business rules)
- `/ref/docs/api/rest-apis.md` (API standards)
