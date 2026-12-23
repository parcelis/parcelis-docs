---
title: Deploy with the Single-Image Docker Build
excerpt: ""
hidden: false
---
Parcelis publishes an optional **single application image**, `parcelis/parcelis`, that bundles the web app, API, worker, nginx, PostgreSQL 18, Redis 8, and MinIO into one container. The published `parcelis/apps` and `parcelis/proxy` modular images continue to be published alongside it.

<Callout icon="⚠️" theme="error">
**Existing PostgreSQL 16 installations**

The supplied Compose files now require PostgreSQL 18. **Before running `up` with the updated files, follow [Upgrade PostgreSQL 16 to 18](doc:upgrade-postgresql).** Prisma migrations do not upgrade the database server. Existing volumes are preserved, and startup is blocked until the data migration is verified.
</Callout>
## When to use the single-image artifact

Use `parcelis/parcelis` when you want:

- One application image and one exposed application port.
- A simpler self-hosted setup that is closer to a single deployable unit.
- The same public URL layout as the modular stack: web app at `/`, tRPC at `/trpc/*`, public API at `/api/*`, job dashboard at `/admin/jobs/`, legacy documentation links at `/docs/` redirecting to `https://docs.parcelis.dev/`.

Use the modular [Docker Compose stack](doc:deploy-with-docker-compose#setting-up-parcelis) when you want to deploy or scale the proxy separately. Note that the web app and API run together inside the `parcelis/apps` image in the modular stack, so neither topology scales the web app independently from the API.

## Image name and tags

The Compose file uses `parcelis/parcelis:latest` by default. Published tags are multi-architecture manifests for `linux/amd64` and `linux/arm64`, and Docker pulls the matching variant automatically.

If you build locally, tag your image as `parcelis/parcelis:latest` before running Compose:

```bash
docker build --target single-image -f Dockerfile.app -t parcelis/parcelis:latest .
```

## Required environment variables

The single-container Compose flow reads `.env.single-image`:

| Variable                                     | Purpose                                                                                                                                                          |
| -------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `WEB_ORIGIN`                                 | Public origin used for CORS and the web app                                                                                                                      |
| `NEXTAUTH_URL`                               | Optional override for the public application URL; defaults to `WEB_ORIGIN` when unset                                                                            |
| `NEXTAUTH_SECRET`                            | Optional. Leave blank to generate and persist it under `/data/secrets/nextauth`                                                                                 |
| `EMAIL_FROM`                                 | Sender address for password reset emails                                                                                                                         |
| `EMAIL_SETTINGS_ENCRYPTION_KEY`              | Optional. Leave blank to generate and persist it under `/data/secrets/email`; keep it stable once set                                                            |
| `WEBHOOK_ENDPOINT_ENCRYPTION_KEY`            | Optional. Leave blank to generate and persist it under `/data/secrets/webhook`; keep it stable once set                                                          |
| `SMTP_HOST`, `SMTP_PORT`, `SMTP_SECURE`      | SMTP server connection settings                                                                                                                                  |
| `SMTP_USER`, `SMTP_PASSWORD`                 | SMTP authentication credentials                                                                                                                                  |

Set external-service overrides only when you do not want a bundled service:

- PostgreSQL: `DATABASE_URL`
- Redis: `REDIS_URL` or `REDIS_HOST`/`REDIS_PORT` (+ `REDIS_PASSWORD` when required)
- S3-compatible storage: `S3_ENDPOINT` (+ related S3 settings)

## Required working directory

The single application image container still expects the Prisma schema to run the migration job. When you run a migration container from the image, set its working directory to `/repo` (the compose example does this) so the bundled `prisma/schema.prisma` resolves correctly.

## Running with Docker

The example below starts the single-image container with an external PostgreSQL service, an external Redis service, and an external S3-compatible storage endpoint:

```bash
docker run -d --name parcelis-single-image \
  -p 3000:3000 \
  -e DATABASE_URL=postgresql://parcelis:parcelis@postgres:5432/parcelis?schema=public \
  -e WEB_ORIGIN=https://parcelis.example.com \
  -e NEXTAUTH_URL=https://parcelis.example.com \
  -e NEXTAUTH_SECRET="$NEXTAUTH_SECRET" \
  -e EMAIL_FROM='Parcelis <no-reply@example.com>' \
  -e EMAIL_SETTINGS_ENCRYPTION_KEY=your-base64-32-byte-key \
  -e SMTP_HOST=smtp.example.com \
  -e SMTP_PORT=465 \
  -e SMTP_SECURE=true \
  -e SMTP_USER=your-smtp-user \
  -e SMTP_PASSWORD=your-smtp-password \
  -e S3_ENDPOINT=https://s3.example.com \
  -e S3_PUBLIC_ENDPOINT=https://s3.example.com \
  -e S3_BUCKET=parcelis-images \
  -e S3_REGION=us-east-1 \
  -e S3_ACCESS_KEY_ID=your-access-key \
  -e S3_SECRET_ACCESS_KEY=your-secret-key \
  -e REDIS_HOST=redis \
  -e REDIS_PORT=6379 \
  -e REDIS_PASSWORD=your-redis-password \
  parcelis/parcelis:v0.4.1
```

Run the migration job as a separate step before starting the application container for the first time or after upgrading the image:

```bash
docker run --rm \
  -e DATABASE_URL=postgresql://parcelis:parcelis@postgres:5432/parcelis?schema=public \
  -w /repo \
  parcelis/parcelis:v0.4.1 \
  pnpm --filter @parcelis/db exec prisma migrate deploy --schema prisma/schema.prisma
```

## Running with Docker Compose

Use the Compose file and single-image environment template from the same application revision:

```bash
cp .env.single-image.example .env.single-image
# edit .env.single-image with your production values

docker compose -f docker-compose-single-image.yml up -d --wait
```

The stack starts one `app-service` container and mounts a named `parcelis-data` volume at `/data`. On startup, the entrypoint:

- selects bundled or external PostgreSQL/Redis/S3 independently from environment settings
- applies `prisma migrate deploy` before starting `api`, `web`, and `nginx`
- initializes bundled MinIO buckets and bundled Redis/PostgreSQL data when those services are enabled
- starts the bundled worker by default when any bundled service is in use (set `PARCELIS_RUN_WORKER=false` to disable)

## Upgrading and running migrations

The NextAuth upgrade removes the database `Session` table. Previous application instances still query it, so use a maintenance window. Back up PostgreSQL, remove every application replica from your load balancer, and wait for in-flight requests to finish. Stop all old application and worker instances, including those on other hosts, before applying migrations. Keep PostgreSQL, Redis, and object storage running.

For Compose deployments, update the image and recreate:

```bash
docker compose -f docker-compose-single-image.yml pull
docker compose -f docker-compose-single-image.yml up -d --remove-orphans
```

If you are moving from the legacy single-image stack with separate `postgres18-data`, `minio-data`, and `redis-data` volumes, copy them into the new `/data` layout before first startup:

```bash
docker run --rm \
  -v postgres18-data:/from-postgres \
  -v minio-data:/from-minio \
  -v redis-data:/from-redis \
  -v parcelis-data:/to \
  alpine sh -euxc 'mkdir -p /to/postgres /to/minio /to/redis && cp -a /from-postgres/. /to/postgres/ && cp -a /from-minio/. /to/minio/ && cp -a /from-redis/. /to/redis/'
```

Keep the same `NEXTAUTH_SECRET`, `EMAIL_SETTINGS_ENCRYPTION_KEY`, and `WEBHOOK_ENDPOINT_ENCRYPTION_KEY` values so existing encrypted settings and sessions remain readable.

If migration fails, keep application traffic disabled until the failure is resolved. Restore traffic only after the new application passes health checks. Users must sign in again. The previous release cannot run against the migrated database; reverting requires restoring the pre-upgrade database backup.

## Trade-offs compared with the modular Compose stack

| Concern                               | Single application image stack                                                              | Modular stack                                                                          |
| ------------------------------------- | ------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| Number of running containers          | One application container plus a worker container plus the migrate and minio-init one-shots | Separate `app` and `worker` containers plus `proxy` plus the same one-shots |
| Image publishes                       | `parcelis/parcelis` only                                                                    | `parcelis/apps` and `parcelis/proxy`                                  |
| Documentation site                    | Hosted independently at `https://docs.parcelis.dev/`                               | Hosted independently at `https://docs.parcelis.dev/`                         |
| Edge routing                          | nginx inside the `parcelis/parcelis` image                                                  | Standalone `parcelis/proxy` image                                                      |
| Independent scaling of proxy | Not supported (bundled into the application image)                                          | Supported                                                                              |
| Independent scaling of web vs API     | Not supported (both run together in either topology)                                        | Not supported (both run together in the `parcelis/apps` image)                          |
| PostgreSQL, Redis, and object storage | Separate services, identical to the modular stack                                           | Separate services, identical to the single-image stack                                 |
| Migration job                         | Uses the `parcelis/parcelis` image with `prisma migrate deploy`                             | Uses the `parcelis/apps` image with `prisma migrate deploy`                             |
| Background worker                     | `worker-service` from the same `parcelis/parcelis` image                                    | `worker-service` from the same `parcelis/apps` image                                    |

Pick the single application image for a simpler deployment topology. Pick the modular stack when you need to deploy or scale the proxy separately from the application. Documentation is hosted independently in both topologies.
