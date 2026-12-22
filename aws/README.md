# NeoBank AWS migration (preparation only)

This directory contains an optional Docker Compose deployment layout for a single EC2 host. It is configuration only: it does not create AWS resources or deploy the application.

## Architecture

- Caddy terminates HTTPS and routes `/api/*` to Spring Boot.
- Angular SSR runs in a Node container.
- Spring Boot runs using the existing `springapp/Dockerfile`.
- MySQL remains on the existing managed database (currently configured as Aiven). No database migration is performed by this setup.
- Only ports 80 and 443 are published. Backend and frontend ports remain on the private Compose network.

## Prerequisites

1. An AWS account with billing alerts and budget notifications configured.
2. An EC2 instance in a supported region, with Docker Engine and the Docker Compose plugin installed.
3. A domain name with DNS A/AAAA records pointing to the EC2 public address.
4. An existing MySQL database reachable from the EC2 instance. Restrict database network access to the EC2 egress address where possible.
5. A reviewed database backup and a tested restore procedure.
6. All application secrets stored only on the EC2 host or in a secrets manager.

Do not assume AWS Free Tier or credits cover every resource. Check current regional pricing before creating an instance, public IPv4 address, storage volume, snapshots, data transfer, or other paid resources.

## Configure on the EC2 host

From a checkout of this repository, create a server-only environment file:

```bash
cp aws/.env.aws.example aws/.env
chmod 600 aws/.env
```

Edit `aws/.env` with the real domain, database connection values, and a newly generated application secret. Do not commit or upload that file. If any credential has ever been committed to Git, rotate it before use.

Build and start only after reviewing the configuration:

```bash
docker compose --env-file aws/.env -f aws/docker-compose.ec2.yml config
docker compose --env-file aws/.env -f aws/docker-compose.ec2.yml build
docker compose --env-file aws/.env -f aws/docker-compose.ec2.yml up -d
docker compose --env-file aws/.env -f aws/docker-compose.ec2.yml ps
```

Caddy obtains and renews TLS certificates automatically when the domain resolves to the host and inbound ports 80/443 are reachable.

## Important application checks before deployment

- The Angular build script runs `replace-env.js`; this deployment passes the public HTTPS backend origin through `BACKEND_API_URL` at image build time. Angular environment values are public client-side configuration, not secrets.
- The Caddy route assumes API URLs use the `/api/` prefix. Confirm this against the actual Angular services and Spring controller mappings before exposing the service. If the API uses other paths, update Caddy routing deliberately.
- The backend's current CORS allow-list in `application.properties` does not automatically include a new AWS domain. Add the exact production frontend origin through a reviewed configuration change before production use.
- `SPRING_JPA_HIBERNATE_DDL_AUTO=validate` is intentionally conservative. Confirm schema compatibility first; do not switch to `update` on a production banking database without a backup and a reviewed migration plan.
- Confirm upload persistence: container-local files are ephemeral across replacement. Configure durable storage before relying on uploaded documents or images.
- Validate SMTP, Firebase, payment integrations, callbacks, WebSockets, session/auth cookies, and any external allow-lists against the new HTTPS domain.
- Run integration and security tests using non-production data before cutover.

## Network and security baseline

- Security group inbound: TCP 80 and 443 from the internet; SSH (22) only from a trusted administrator IP or use AWS Systems Manager.
- Do not expose 8080 or 4000 publicly.
- Use least-privilege IAM, encrypted EBS, encrypted database connections, patching, log retention, backups, and AWS billing alerts.
- Never put AWS access keys, database passwords, JWT/auth secrets, private keys, or real `.env` files in this repository.

## Rollback

Keep the existing hosting and database unchanged during validation. Do not change DNS until the AWS environment has passed acceptance tests. For rollback, point DNS back to the previous host and retain the original database as the system of record. Do not run destructive schema changes during the migration.

## Status

Preparation only. No AWS infrastructure, DNS, database, or production deployment is created by these files.
