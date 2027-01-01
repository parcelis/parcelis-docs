---
title: Bug reproduction workflow
---

The Bug Reproduction GitHub Actions workflow can post issue updates using a GitHub App.

Install the app on the repository with **Issues** read and write permission. In repository
settings, add the Actions variables `PARCELIS_BUG_REPRO_USE_APP=true` and
`ASSIGNMENT_APP_ID` with the app ID. Store its private key in the Actions secret
`ASSIGNMENT_APP_PRIVATE_KEY`. Parcelis repositories can reuse the existing Parcelis Bot
credentials. Other repositories can supply their own app credentials using these names.

The workflow uses the default GitHub Actions identity when the app switch is unset.
It updates status comments authored by the active identity. Changing identities creates
a new status comment for issues previously reported by another bot.

For intake activation and reproduction settings, see the
[workflow guide](https://github.com/parcelis/parcelis/blob/main/scripts/bug-repro/README.md).
