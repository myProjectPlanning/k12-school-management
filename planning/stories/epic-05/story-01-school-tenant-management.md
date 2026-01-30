# Story: School Tenant Management

## Outcome
Schools can register on the platform with a unique subdomain. Each school's data is isolated from others. Platform admins can manage multiple schools. Schools can configure basic settings and branding.

## Scope

### Included
- Register new school (create profile)
- Assign unique subdomain (e.g., school-name.app.com.br)
- School information (name, CNPJ, address, phone, email)
- School branding (logo URL, primary color)
- Basic configuration (academic year, timezone)
- School status (ACTIVE, SUSPENDED, TRIAL)
- List all schools (for platform admins)
- Update school information
- Tenant isolation enforcement (tenant_id filtering)

### Out of Scope
- Custom domain names (Phase 2)
- Advanced configuration (grading scales, terms) (Phase 2)
- School migration tools (Phase 2)
- School archiving/deletion (Phase 2)
- Multi-language support per school (Phase 2)

## Test Reference
- Architecture documentation and design specs
- School registration flow
- Subdomain uniqueness validation
- Tenant isolation verification

## Release Condition
- [ ] School can be registered
- [ ] Subdomain is unique
- [ ] School profile is created
- [ ] School branding (logo, colors) is saved
- [ ] Basic configuration is persisted
- [ ] Platform admins can list all schools
- [ ] Platform admins can update school
- [ ] All school data is filtered by tenant_id
- [ ] Cross-tenant queries are blocked
- [ ] Subdomain routing via API Gateway works
- [ ] Tenant context is propagated to all services

## Sources

### API Contracts
- `/ref/shared/api-contracts/school-service.yaml`

### API Endpoints
- `POST /api/v1/schools` - Register school (platform admin only)
- `GET /api/v1/schools` - List schools (platform admin only)
- `GET /api/v1/schools/{id}` - Get school
- `PATCH /api/v1/schools/{id}` - Update school
- `GET /api/v1/schools/me` - Get current school (tenant context)

### Database Schema
- `schools` table (id, subdomain, name, cnpj, address, phone, email, logo_url, settings_json, status, created_at)
- `school_configurations` table (id, school_id, key, value)

### Tenant Identification
1. Subdomain extracted from request (e.g., "escola-sao-jose" from escola-sao-jose.app.com.br)
2. API Gateway adds `X-Tenant-Id` header
3. Services filter all queries by `tenant_id`
4. JWT tokens also include `tenant_id` claim

### Tenant Isolation
- All tenant-aware tables have `tenant_id` column
- Hibernate filter automatically adds `WHERE tenant_id = ?`
- Cross-tenant queries blocked at application layer
- Audit logging tracks all data access with `tenant_id`

### School Configuration Examples
```json
{
  "academic_year": "2025",
  "timezone": "America/Sao_Paulo",
  "locale": "pt-BR",
  "attendance_codes": ["PRESENT", "ABSENT", "EXCUSED", "LATE"],
  "grading_scales": {...}
}
```

### API Gateway Routing
```
escola-sao-jose.app.com.br/* → Extract "escola-sao-jose"
Lookup tenant_id by subdomain
Add X-Tenant-Id header
Route to appropriate service
```

### Authorization
- School registration: PLATFORM_ADMIN only
- School updates: SCHOOL_ADMIN or PLATFORM_ADMIN
- School viewing: All authenticated users (tenant context)
