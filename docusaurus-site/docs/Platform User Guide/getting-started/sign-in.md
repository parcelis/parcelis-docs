---
title: Sign In
slug: /sign-in
---
Parcelis requires an account before you can access the workspace.

1. Open the sign-in page.
2. Enter your email address and password.
3. Select **Sign in**.

New users can select **Create account** on the same page. Parcelis sends a verification link to the supplied email
address; opening it activates the account before sign-in. Passwords must be at least 12 characters long.
If the link expires, try signing in and select **Resend verification email**.

If sign-in is temporarily unavailable, the login page shows an error and keeps the form open. Contact your
administrator so they can check the authentication service configuration.

If you create your account with **Demo install**, sign in with that account in the same browser
to open the demo welcome page. Select **Continue setup** to open Properties. The page also
links to Tenants, Leases, and Income, where you can manage the sample records and invoices.

For local development, `pnpm db:seed` creates a bootstrap administrator if the account does not
already exist. Set `SEED_ADMIN_EMAIL` to an unused address and set `SEED_ADMIN_PASSWORD` to a unique
password of at least 12 characters. Seed reruns keep existing administrator passwords.

Sign out is available from the **My Account** menu at the bottom of the sidebar. Signing out clears this browser's session cookie and signs out other open tabs in the same browser.

Sessions use a seven-day lifetime that NextAuth can renew when checking the session. There is no inactivity timeout. If your session expires, sign in again.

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
