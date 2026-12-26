---
title: Sign In
slug: /sign-in
---
Parcelis requires an account before you can access the workspace.

1. Open the sign-in page.
2. Enter your email address and password.
3. Select **Sign in**.

If sign-in is temporarily unavailable, the login page shows an error and keeps the form open. Contact your
administrator so they can check the authentication service configuration.

## Set up a new installation

On a new installation, select **Set up Parcelis** on the sign-in page. Choose **Fresh install** for required
setup data or **Demo install** to include starter records. Enter the initial administrator’s email address
and a password of at least 12 characters. Select **Create account**, then open the verification link sent to
that address.

Parcelis creates the initial organization and closes public setup as soon as it creates the administrator
account. If the link expires, try signing in and select **Resend verification email**. After signing in, the
administrator can add users from **Settings → Security → Users**.

If you create your account with **Demo install**, sign in with that account in the same browser
to open the demo welcome page. Select **Continue setup** to open Properties. The page also
links to Tenants, Leases, and Income, where you can manage the sample records and invoices.

For local development, see [Contributor Setup](../../For%20contributors/contributor-getting-started.md) for
command-line seeding and instructions for running a separate seed-managed database.

## Sign out

Sign out is available from the **My Account** menu at the bottom of the sidebar. Signing out clears this browser's session cookie and signs out other open tabs in the same browser.

Sessions use a seven-day lifetime that NextAuth can renew when checking the session. There is no inactivity timeout. If your session expires, sign in again.

## Sign in to the tenant portal

Open `/portal/login` on your Parcelis site. Enter the email and password for your tenant portal account, then select
**Sign in**. The overview shows your linked tenant profiles and their organizations. Select **Sign out** at the top
of the page when you are finished.

The staff workspace and tenant portal use separate accounts. Signing into either replaces the current browser
session. Account invitations and password recovery for tenant portal accounts are planned for a follow-up.

For local development, set `SEED_TENANT_PORTAL_PASSWORD` in your local environment to a unique password of at least
12 characters and run `pnpm db:seed:demo` with `ENVIRONMENT=development`. Sign in at `/portal/login` as
`maya.ellis@example.com` with that password. Later seed runs preserve the existing portal account and password.

## Reset a forgotten password

Select **Forgot your password?** beneath the sign-in button, then enter your email address. If an active account uses
that address, Parcelis sends a one-time reset link that expires after 30 minutes. Open the link, choose and confirm a
new password of at least 12 characters, then sign in with the new password. Parcelis sends a security notice
to your sign-in email and signs out existing sessions when they next check your account.

## Change your password

Open **My Account** and select **Change password**. Enter your current password, then enter and re-enter a new
password of at least 12 characters. The new password entries must match before the update can be submitted. You can
also change your password from the **Account info** card on **My Profile**. Parcelis sends a security
notice to your sign-in email.

If you receive a password-change notice you didn't expect, reset your password from your usual Parcelis
sign-in page. Contact your Parcelis administrator if you need help securing your account.
