# Task: School Service API

## Tech Domain
backend

## Input
- OpenAPI spec: `/ref/shared/api-contracts/school-service.yaml`
- Architecture: `/ref/docs/architecture/multitenancy.md`

## Output
RESTful API endpoints for School Service:
- `POST /api/v1/schools` - Register school (platform admin only)
- `GET /api/v1/schools` - List all schools (platform admin only)
- `GET /api/v1/schools/{id}` - Get school
- `PATCH /api/v1/schools/{id}` - Update school
- `GET /api/v1/schools/me` - Get current school (from tenant context)
- `POST /api/v1/schools/{id}/configurations` - Set configuration key-value
- `GET /api/v1/schools/{id}/configurations` - Get all configurations

## Validation
- [ ] School registration only for PLATFORM_ADMIN role
- [ ] Subdomain uniqueness validated
- [ ] School updates restricted to SCHOOL_ADMIN or PLATFORM_ADMIN
- [ ] Configuration key-value persisted as JSONB
- [ ] All queries filtered by tenant_id
- [ ] Subdomain format validated (lowercase, alphanumeric, hyphens)

## Sources
- `/ref/shared/api-contracts/school-service.yaml`
- `/ref/docs/architecture/multitenancy.md`
- `/ref/docs/architecture/api-gateway.md`
