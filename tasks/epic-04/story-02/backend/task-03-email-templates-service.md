# Task: Email Templates Service

## Tech Domain
backend

## Input
- Feature spec: `/ref/docs/features/admin/user_management.md` (Invitation Flow section)
- Email content requirements

## Output
Email template service in Identity Service:
- `EmailTemplateService` - generates and sends emails
- Email types:
  - USER_INVITATION: Invitation with temporary password
  - PASSWORD_RESET: Password reset link
  - ACCOUNT_ACTIVATION: Welcome email after activation
- Email templates:
  - HTML templates (responsive design)
  - Plain text fallback
  - Brazilian Portuguese localization
  - School branding (logo, colors, name)
- Template variables:
  - user_name, temporary_password, activation_link, reset_link
  - school_name, school_logo, support_email
- Email service integration (SMTP or API)
- Email sending error handling and retry
- Email logging (tracking sent emails)

## Validation
- [ ] Invitation email includes temporary password
- [ ] Password reset email includes reset link
- [ ] Reset link expires in 24 hours
- [ ] Templates are responsive and accessible
- [ ] School branding applied to all emails
- [ ] Brazilian Portuguese text reviewed
- [ ] Failed sends logged and retried (3 attempts)
- [ ] Email sending completes < 5 seconds
- [ ] Integration tests verify email content
- [ ] Email preview for testing

## Sources
- `/ref/docs/features/admin/user_management.md`
- `/ref/docs/features/notifications/email_notifications.md` (email infrastructure)
