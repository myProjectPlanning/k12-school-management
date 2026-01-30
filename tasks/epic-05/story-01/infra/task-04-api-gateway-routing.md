# Task: API Gateway Tenant Routing

## Tech Domain
infra

## Input
- Architecture: `/ref/docs/architecture/api-gateway.md`
- Design document: `/ref/docs/plans/2025-01-30-k12-school-management-design.md`

## Output
nginx API Gateway configuration for tenant routing:
- Subdomain-based tenant extraction
- Tenant lookup (subdomain → tenant_id)
- X-Tenant-Id header injection
- SSL termination (Let's Encrypt)
- Request routing to backend services:
  - /identity/* → Identity Service (port 8081)
  - /schools/* → School Service (port 8082)
  - /communications/* → Communication Service (port 8083)
  - /notifications/* → Notification Service (port 8084)
  - /admin/* → Admin Service (port 8085)
- Static file serving (web admin panel)
- Rate limiting per tenant
- Health check endpoints

## Validation
- [ ] Subdomain extraction works (e.g., "escola-sao-jose" from escola-sao-jose.app.com.br)
- [ ] Tenant lookup via School Service API
- [ ] X-Tenant-Id header added to all requests
- [ ] Routing to correct services based on path prefix
- [ ] SSL certificates auto-renewed with Let's Encrypt
- [ ] Rate limiting configured (100 req/min per tenant)
- [ ] Static files served correctly
- [ ] Health checks pass for all services

## Sources
- `/ref/docs/architecture/api-gateway.md`
- `/ref/docs/plans/2025-01-30-k12-school-management-design.md`
- nginx documentation
