---
title: Email Configuration
slug: /email-configuration
---
Parcelis sends transactional email through SMTP. The SMTP values in your deployment environment provide the default configuration. An organization owner or administrator can optionally save a separate SMTP configuration in **Settings → Organization → Email**; that configuration takes precedence for email sent for that organization.

## Configure the deployment environment

Add the following values to `.env` for local development or `.env.production` for a Docker Compose deployment. Replace the example values with credentials from your SMTP provider.

```dotenv
# Transactional Email Configuration
EMAIL_FROM="Parcelis <no-reply@example.com>"
SMTP_HOST="smtp.example.com"
SMTP_PORT="465"
SMTP_SECURE="true"
SMTP_USER="your-smtp-user"
SMTP_PASSWORD="your-smtp-password"

# Required to save organization-level SMTP passwords
EMAIL_SETTINGS_ENCRYPTION_KEY="your-base64-encoded-32-byte-key"
```

| Variable                        | Required                                       | Description                                                                                                                                  |
| ------------------------------- | ---------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| `EMAIL_FROM`                    | Yes                                            | Sender shown on transactional messages. Use a mailbox or domain that your SMTP provider permits.                                             |
| `SMTP_HOST`                     | Yes                                            | SMTP server hostname.                                                                                                                        |
| `SMTP_PORT`                     | Yes                                            | SMTP server TCP port, from `1` to `65535`. Common values are `465` for implicit TLS and `587` for STARTTLS.                                  |
| `SMTP_SECURE`                   | Yes                                            | Set to `true` for implicit TLS, commonly port `465`; set to `false` for a non-implicit-TLS connection. It must be exactly `true` or `false`. |
| `SMTP_USER`                     | Yes                                            | SMTP authentication username.                                                                                                                |
| `SMTP_PASSWORD`                 | Yes                                            | SMTP authentication password or provider-issued app password. Keep it out of version control.                                                |
| `EMAIL_SETTINGS_ENCRYPTION_KEY` | Required to save organization SMTP credentials | A base64-encoded 32-byte secret used to encrypt saved organization SMTP passwords.                                                           |

For example, generate an encryption key with:

```bash
openssl rand -base64 32
```

Keep `EMAIL_SETTINGS_ENCRYPTION_KEY` stable and provide the same value to every API and worker instance. The worker loads the organization’s current saved SMTP settings when delivering queued email. Changing or losing it prevents Parcelis from decrypting previously saved organization SMTP passwords. It does not replace the deployment `SMTP_PASSWORD`.

## TLS and STARTTLS

The deployment variables distinguish only implicit TLS from a non-implicit-TLS connection:

- For a provider that uses implicit TLS, set `SMTP_SECURE="true"` and use its TLS port, commonly `465`.
- For a provider that uses STARTTLS, set `SMTP_SECURE="false"` and use its STARTTLS port, commonly `587`.

For organization-level settings, choose **TLS** for implicit TLS or **STARTTLS** for STARTTLS in the Email settings page. The organization form also supports an unencrypted connection only when explicitly required by the provider.

## Verify delivery

After starting the application with the new environment values, use **Settings → Organization → Email** and select **Send test email** after saving an organization configuration. If the organization has no saved configuration, account verification, password reset, and account security notices use the deployment SMTP values.

Do not commit `.env` or `.env.production` files containing SMTP credentials or encryption keys.

## Background delivery and recovery

For accounts with a default organization, account verification and password reset emails are recorded in PostgreSQL before they are sent. A scheduled email remains there until its due time, so a Redis outage does not erase the pending work. The worker dispatches due events to BullMQ and checks about once a minute for dispatched emails whose Redis job is missing. It restores those jobs using the original job ID. Legacy accounts without a default organization still use direct SMTP delivery and do not have this outbox recovery.

Confirmed sign-in email changes queue a security notice to the previous address. Completed password changes
and resets queue one to the current sign-in address. Parcelis records the notice in the same PostgreSQL
transaction as the account change. It uses the account's default organization for delivery, or an existing
organization membership when no default is set. An administrator must add accounts without an organization
to one before those users can change their sign-in email or change or reset their password.

New Redis jobs carry a reference to the PostgreSQL outbox event. The worker reads the email content and action link from PostgreSQL when it processes the job. The jobs dashboard and failed-event responses omit action links. Worker delivery errors record the failure category without storing the SMTP server's reply, which can contain message content.

Stop all old workers before starting the updated workers. The new worker rewrites older jobs when they are picked up or recovered. Completed and failed jobs retained from before the upgrade may still contain their original data in Redis. Treat that queue history and any Redis backups taken before the upgrade as sensitive.

```mermaid
flowchart LR
    A["Account email requested or security change completed"] --> B["PostgreSQL saves<br/>account change or token + email work"]
    B -->|"When due"| C["Dispatcher"]
    C --> D["Redis job<br/>with outbox reference"]
    D --> E["Email worker"]
    E --> F["SMTP provider"]
    F -->|"Accepted"| G["Mark sent"]
    F -->|"Temporary error"| H["Retry, up to 3 attempts"]
    H --> E
    F -->|"Permanent error or final failure"| I["Mark failed"]

    B -. "Durable record" .-> J["Recovery check<br/>about every minute"]
    D -. "Job disappears" .-> J
    J -->|"Restore using same ID"| D
```

The worker renders account verification, password-reset links, and account security notices with Parcelis email templates before sending them. Older queued notifications with a plain-text body remain deliverable. The worker makes up to three delivery attempts. Temporary SMTP and database failures are retried with exponential backoff; permanent SMTP failures and invalid email settings stop immediately. The delivery record tracks attempts and ends as `sent` or `failed`.

Deploy the updated worker before the API so the worker can read reference-only jobs and render account security notices.

Recovery avoids adding another queued job when the original still exists. Email delivery is nevertheless **at least once**: if an SMTP server accepts an email immediately before the worker loses its progress record, a recovered job can send that email again. Parcelis cannot guarantee exactly one email across an SMTP and Redis failure.

See [Back up and recover Parcelis](backup-and-recovery.md) for the recovery exercise and production readiness checklist.

## Upgrade workers for lease admin reminders

Lease admin reminders introduce a new lease-reminder job and email template. Older workers cannot
process these formats. The new worker can create reminder work during reconciliation, even before
an administrator edits the new settings.

1. Apply the additive organization reminder migration before starting the updated application or worker.
2. Stop and drain all older workers before starting the reminder-capable worker. Do not run old and new
   worker versions concurrently against the same database and Redis queues during this upgrade.
3. Start the updated worker, then update the API and web application. Check worker health and failed
   deliveries after deployment. Saved organization SMTP settings and deployment SMTP fallback still apply.

Before rolling back to an older worker, disable both reminders while the compatible API is available.
Keep compatible workers running until pending and in-flight lease-reminder jobs and their reminder-email
jobs have drained. Confirm that no reminder work remains for the older worker to claim, then stop the
compatible workers before starting the older version. Preserve delivery records and idempotency keys.
If incompatible workers have already failed reminder work, restore compatible workers and inspect the
failed outbox events and deliveries; replay only work that is still inside the reminder delivery window.

Reminder recovery rechecks the original schedule and current eligibility. It can resume skipped jobs
and emails suppressed because eligibility was temporarily lost. Actual SMTP failures retain their normal
retry policy; reconciliation does not erase dispatch backoff or resend accepted messages.

Existing v1 reminder-email payloads remain readable when they have no explicit reminder date. The worker
recovers the original date from the event's scoped idempotency key rather than recomputing it from settings.
No queued-row migration or deletion is needed. Recovery runs separately from normal outbox polling with
an overlap guard, so a slow recovery scan does not hold up unrelated events or polling heartbeats.
