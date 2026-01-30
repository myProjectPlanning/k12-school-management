# Task: Tenant Isolation Filter

## Tech Domain
backend

## Input
- Architecture: `/ref/docs/architecture/multitenancy.md`
- Design document: `/ref/docs/plans/2025-01-30-k12-school-management-design.md`

## Output
Hibernate filter for automatic tenant isolation across all services:
- `TenantFilter` - Hibernate filter auto-adds `WHERE tenant_id = ?`
- Filter activated by `TenantContext` (from JWT or subdomain)
- Applied to all entities with `@FilterDef` and `@Filter` annotations
- Cross-tenant query prevention at service layer
- Audit logging of tenant_id on all data access

## Validation
- [ ] All entities with tenant_id have filter defined
- [ ] Filter automatically applied to all queries
- [ ] TenantContext populated from JWT token
- [ ] TenantContext populated from X-Tenant-Id header (API Gateway)
- [ ] Cross-tenant queries throw exception
- [ ] Audit logging includes tenant_id
- [ ] Integration tests verify isolation

## Sources
- `/ref/docs/architecture/multitenancy.md`
- `/ref/docs/plans/2025-01-30-k12-school-management-design.md`
- Hibernate Filter documentation
