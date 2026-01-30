# Capability Map

## Discovered Capabilities

### User-Facing Capabilities

#### Communication Capabilities
- **Direct Messaging**: Private teacher ↔ parent messaging with attachments
- **Class Announcements**: Teacher to class announcements with priority levels
- **School Announcements**: Admin to all users announcements
- **Message Search**: Search conversations by content
- **Read Receipts**: Track when messages are read
- **Conversation History**: View full conversation threads

#### Administrative Capabilities
- **User Management**: Invite, activate, deactivate users
- **Role Assignment**: Assign roles (ADMIN, TEACHER, STAFF, PARENT)
- **Student Records**: Create and manage student profiles
- **Parent Linking**: Link parents to students (1-2 parents)
- **Class Enrollment**: Enroll students in classes
- **Attendance Tracking**: Mark daily attendance with codes
- **Attendance Reports**: View history and generate reports

#### Notification Capabilities
- **Mobile Push Notifications**: Real-time FCM/APNs notifications
- **Email Notifications**: Email with digest options
- **Quiet Hours**: Suppress non-urgent notifications during set hours
- **Notification Preferences**: Customize notification types
- **Notification Consolidation**: Group similar notifications
- **Notification History**: View past notifications

### System Capabilities

#### Infrastructure Capabilities
- **Multitenancy**: Support multiple schools on shared infrastructure
- **Tenant Isolation**: Row-level security per tenant
- **Subdomain Routing**: Tenant identification via subdomain
- **API Gateway**: nginx reverse proxy with SSL

#### Security Capabilities
- **Authentication**: JWT-based authentication
- **Authorization**: Role-based access control
- **Password Management**: Secure password hashing and reset
- **Account Lockout**: Failed attempt lockout
- **Audit Logging**: Track all user actions

#### Integration Capabilities
- **Event Bus**: RabbitMQ for asynchronous communication
- **Event Publishing**: Services publish domain events
- **Event Consumption**: Services consume relevant events
- **Dead Letter Queue**: Failed event handling

## Epic → Capability Mapping

| Epic | Primary Capabilities | Secondary Capabilities |
|------|---------------------|----------------------|
| **Epic 01: School Communication** | Direct Messaging, Class Announcements, School Announcements | Message Search, Read Receipts, Attachments |
| **Epic 02: Notification System** | Mobile Push, Email Notifications, Quiet Hours, Preferences, Consolidation | Notification History, Rich Notifications |
| **Epic 03: Student Administration** | Student Records, Parent Linking, Class Enrollment, Attendance Tracking, Attendance Reports | Bulk Attendance, Attendance Rate Calculation |
| **Epic 04: User & Identity Management** | Authentication, Authorization, User Management, Role Assignment, Password Management, Account Lockout | User Lifecycle, Audit Logging, Bulk Import |
| **Epic 05: School Administration** | Multitenancy, Tenant Isolation, Subdomain Routing, School Configuration, API Gateway | School Branding, Platform Administration |

## Technical Domain Distribution

| Technical Domain | Task Count | Percentage |
|------------------|------------|------------|
| **backend** | 30 | 52% |
| **database** | 10 | 17% |
| **frontend** | 7 | 12% |
| **mobile-android** | 6 | 10% |
| **mobile-ios** | 5 | 9% |
| **infra** | 1 | 2% |
| **Total** | 58 | 100% |

## Capability Reusability

### Highly Reusable Capabilities
- **Tenant Isolation Filter** (Epic 05): Used by all services for data isolation
- **JWT Authentication** (Epic 04): Used by all API endpoints
- **Event Bus Integration** (Epic 01, 03): Pattern reused for all event publishing/consuming
- **Notification Service** (Epic 02): Used by all features requiring notifications

### Cross-Cutting Concerns
- **Tenant Isolation**: Applied to all data access
- **Authentication**: Required for all features
- **Authorization**: Role checks on all endpoints
- **Audit Logging**: Track all user actions
- **Error Handling**: Consistent error responses (RFC 7807)
- **API Documentation**: OpenAPI specs for all services
