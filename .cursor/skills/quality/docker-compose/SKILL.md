---
name: docker-compose
description: Authors Docker Compose for local interview infra with pins, healthchecks, and isolation. Use when adding local dependencies.
---

# Docker Compose

## Instructions
1. Pin image versions.
2. Add healthchecks and dependency `condition: service_healthy` when needed.
3. Use named volumes for stateful services.
4. Expose only required ports; set resource limits when useful.
5. Document env vars; never commit secrets.

## Constraints
- No Docker socket mounts for untrusted apps.
- No privileged mode unless explicitly approved.

## Verification
- `docker compose config` valid
- Services become healthy

## Expected output
Compose snippet + run/verify commands.
