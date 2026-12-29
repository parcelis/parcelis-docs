---
title: Back up and recover Parcelis
---

Use this runbook to restore a self-hosted Parcelis installation after losing its database or upload storage. Practice on a separate installation before relying on the procedure during an outage.

## Prepare a recovery set

1. Record the application image version, PostgreSQL major version, storage endpoint and bucket names, and the time of the backup. Record where operators can retrieve the required secrets from the secret store.
2. Put the application in maintenance mode and stop every process that can write database records or objects, including workers and scheduled tasks. Keep the database and object storage running.
3. Take a PostgreSQL custom-format dump and copy the upload bucket to a new, access-controlled backup location. Run the commands below with the PostgreSQL client for your server version and an authenticated S3 client configured with the appropriate aliases. Use a PostgreSQL service definition or password file for credentials.
4. Capture the object inventory, including key, size and checksum where available. Preserve object metadata and record how to recreate bucket policy, CORS, encryption and lifecycle settings. If you use versioned objects, use your provider's backup procedure for any versions you need.
5. Check that both copies completed before resuming writes. Store the pair off-host with encryption, access controls and an expiration policy. Choose backup frequency and retention based on how much recent work you can afford to lose.

```sh
umask 077
BACKUP_DIR="./parcelis-recovery-2026-12-20"
mkdir "$BACKUP_DIR" &&
  pg_dump --dbname=service=parcelis-source --format=custom --file="$BACKUP_DIR/parcelis.dump" &&
  pg_restore --list "$BACKUP_DIR/parcelis.dump" &&
  mc mirror "source/parcelis-images" "backup/recovery-sets/2026-12-20/uploads"
```

Replace the sample date, aliases and bucket names with values for your installation. Use a fresh directory and a fresh object prefix for each recovery set. Treat the dump and inventory as private. Repeat the object copy for any additional buckets that hold installation data.

## Restore and verify

1. Create a separate empty PostgreSQL database and private upload bucket. Keep the site off public traffic. Disable outbound integrations and use a test SMTP server during rehearsal. Use a fresh Redis instance for a rehearsal.
2. Restore the database and objects from the same recovery set. Stop on the first error. If a restore fails, use a fresh destination for the next attempt.
3. Configure Parcelis to use the restored services. Retrieve the original encryption keys from the secret store so saved settings remain readable. Start with the application version that created the backup. If upgrading, follow the [PostgreSQL upgrade guide](upgrade-postgresql.md) and apply the supported application migrations before serving traffic.

```sh
pg_restore --dbname=service=parcelis-restore --exit-on-error --single-transaction \
  "$BACKUP_DIR/parcelis.dump" &&
  mc mirror "backup/recovery-sets/2026-12-20/uploads" "restore/parcelis-images"
```

4. Check readiness and sign in. Open representative properties, tenants, leases and invoices. Download an existing upload and compare its contents with the backup. Create a test record and upload to verify new writes. Check private bucket access and inspect worker health before reopening traffic.
5. Record the backup timestamp, versions, time to verified recovery, test results and any missing records or objects. If the restored database is older than your previous installation, reconcile writes and external actions made after the backup before restarting live delivery. Emails and payments already accepted by external providers can still exist after restoring an older database.

The repository's disposable infrastructure smoke check runs with `node --test scripts/recovery.integration.mjs` from the application checkout. It requires Docker and installed workspace dependencies. It applies Prisma migrations, seeds demo data, and checks that properties, tenants, leases, invoices, and a linked upload survive restoration. The application checks above are the acceptance steps for your own deployment. To include browser sign-in and a download of the restored property image, install Playwright Chromium and run `PARCELIS_RECOVERY_BROWSER=1 node --test scripts/recovery.integration.mjs`. The browser exercise starts separate local API and web servers against the restored services. Maintainers can also run **Recovery Rehearsal** from the application repository’s Actions tab. It runs the browser restore and PostgreSQL major upgrade checks on an isolated runner.

## Recover failed background work

Open the administrator jobs dashboard and locate the failed job by queue, job ID, or outbox event ID. Check the [status monitor](status-monitor.md) and worker logs for the failing dependency. Restore that dependency before retrying.

- For a failed outbox dispatch, list and replay the failed event in its organization using the administrator outbox procedures. A dispatched event with a failed queue job belongs in the jobs dashboard.
- After Redis loss, allow the worker to reconcile durable work. Check the current database state and retained jobs before replaying anything manually. Lease reconciliation handles missed lifecycle transitions.
- For email, check the transport and organization settings using the [email configuration guide](email-configuration.md). Confirm provider acceptance before manually retrying an ambiguous delivery. Accounts without a default organization can use direct SMTP and have no outbox event to replay.
- For billing, check the invoice and provider state before retrying. Record the job ID and resulting invoice or payment state. Escalate a discrepancy before attempting another retry.

## Record production readiness

Record the date, environment and evidence for each item. Mark each item verified, failed or unverified. Keep secret values, cookie values, personal data, and provider credentials out of the record.

- Backup schedule, retention, last successful backup and last verified restore for both data stores.
- Secret store locations and recovery access for database, object storage, Redis, SMTP, `NEXTAUTH_SECRET` and `EMAIL_SETTINGS_ENCRYPTION_KEY`. Confirm the required secrets are consistent across the relevant services.
- Public HTTPS origin and certificate, proxy forwarding, and secure session-cookie behavior after sign-in. Confirm `NEXTAUTH_URL` matches the public origin.
- SMTP TLS mode, authentication, approved sender, deployment fallback and any organization override.
- Status monitor and alert destination. During a disposable exercise, stop the worker or interrupt SMTP, observe the degraded state and webhook receipt, then confirm the recovery notification. Record who receives and acts on it. In production, use existing incident or monitoring evidence for this checklist.
