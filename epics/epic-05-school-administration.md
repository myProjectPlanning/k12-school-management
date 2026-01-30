# Epic: School Administration

## Value
Enables multitenant SaaS platform supporting multiple schools on shared infrastructure. Each school has isolated data, configurable settings, and branded experience. Foundation for platform scalability and self-service school onboarding.

## Primary Capability
Establishes tenant management infrastructure supporting school profiles, tenant identification (subdomain-based), configuration management, and platform administration features.

## Depends On
None (foundational epic)

## Enables
- **Epic 04: User & Identity Management** (tenant-scoped users)
- **Epic 01: School Communication** (school announcements)
- **Epic 03: Student Administration** (school-specific classes and students)
- All other tenant-scoped features

## Success Metric
- **Week 1**: 3 pilot schools successfully onboarded
- **Month 1**: 10 schools on platform
- **Month 3**: 95%+ uptime across all tenants
- **Month 3**: < 100ms average API response time per tenant

## Exit Criteria
- [ ] Schools can register (create profile)
- [ ] Subdomain-based tenant routing works
- [ ] Each school's data is isolated (tenant_id filtering)
- [ ] School configuration is manageable
- [ ] School branding (logo, colors, name) is displayed
- [ ] Admins can manage school settings
- [ ] Platform admins can view all schools
- [ ] Tenant context is propagated to all services
- [ ] Cross-tenant data access is blocked
- [ ] API Gateway routing by subdomain works

## Iterations

### Foundation
- School registration/profile
- Subdomain-based tenant identification
- Basic school configuration
- Tenant isolation enforcement

### Minimal
- School branding (logo, colors)
- Configuration management (feature flags, settings)
- School administration panel
- API Gateway tenant routing

### Expansion
- Advanced configuration (academic year, grading scales)
- School analytics and reporting
- Bulk school import (for platform admins)
- School onboarding wizard

### Hardening
- School migration tools
- School archiving/deletion
- Multi-language support per school
- Advanced branding (custom domains)

## Sources

### API Contracts
- `/ref/shared/api-contracts/school-service.yaml`

### Architecture
- `/ref/docs/architecture/system-overview.md` (School Service)
- `/ref/docs/architecture/multitenancy.md` (tenant strategy)
- `/ref/docs/architecture/api-gateway.md` (subdomain routing)
- `/ref/docs/architecture/microservices.md` (service boundaries)

### Design
- `/ref/docs/plans/2025-01-30-k12-school-management-design.md` (Multitenancy architecture)
- `/ref/docs/plans/2025-01-30-k12-school-management-design.md` (School Service data model)

### Infrastructure
- `/ref/docs/deployment/production-guide.md` (Docker Compose setup)
