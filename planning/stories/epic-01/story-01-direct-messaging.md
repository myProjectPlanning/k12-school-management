# Story: Direct Teacher-Parent Messaging

## Outcome
Teachers and parents can send and receive private messages about student progress, concerns, and updates. Both parties can view conversation history and see when messages are read.

## Scope

### Included
- Direct messaging between teachers and parents
- Message creation and delivery
- Conversation history viewing
- Read receipts (message read status)
- Message search by content
- File attachments (up to 10MB, 5 files)
- Support for TEXT, IMAGE, FILE message types

### Out of Scope
- Message editing after sending (Phase 2)
- Message deletion/recall (Phase 2)
- Group messaging beyond class announcements
- Voice/video messages (Phase 3)
- Message reactions (Phase 2)

## Test Reference
- `/ref/shared/gherkin-features/communications/send_direct_message.feature`
  - Teacher sends message to parent
  - Teacher sends message with attachment
  - Teacher sends message with multiple attachments
  - Cannot send message with empty content
  - Cannot send message exceeding size limit
  - Parent replies to teacher message
  - Teacher views conversation history
  - Message delivery fails
  - Teacher searches messages
  - Message with special characters and emoji

## Release Condition
- [ ] Teacher can compose and send message to parent
- [ ] Parent receives push notification when message arrives
- [ ] Parent can reply to message
- [ ] Both parties can view full conversation history
- [ ] Read receipts update when message is opened
- [ ] File attachments upload successfully
- [ ] Messages are searchable by content
- [ ] All messages are filtered by tenant_id
- [ ] Rate limiting (100 messages/hour) is enforced

## Sources

### Feature Documentation
- `/ref/docs/features/communications/direct_messaging.md`

### API Endpoints
- `POST /api/v1/communications/conversations/{id}/messages` - Send message
- `GET /api/v1/communications/conversations/{id}/messages` - Get conversation messages
- `POST /api/v1/communications/messages/{id}/read` - Mark as read
- `GET /api/v1/communications/conversations` - List conversations

### Events
- `communication.message.created` → Triggers notification
- `communication.message.updated` → Updates notification
- `communication.conversation.created` → Notifies participants

### Database Schema
- `conversations` table (id, tenant_id, type, participant_ids)
- `messages` table (id, tenant_id, conversation_id, sender_id, content)
- `message_attachments` table (id, message_id, file_url, file_name)
- `message_receipts` table (id, message_id, user_id, read_at)
