---
title: PayPal Invoice Payments
slug: /paypal-invoice-payments
---

Use PayPal Complete Payments Platform to collect invoice payments in Parcelis. Each organization connects one PayPal account that receives funds for its invoices.

## Configure the installation

Create a Platform REST app in PayPal and test it in sandbox first. PayPal partner approval is required for live payments. Confirm the rent collection use case and card processing availability with PayPal. [PayPal platform setup](https://developer.paypal.com/platforms/get-started/)

Set `PAYPAL_SETTINGS_ENCRYPTION_KEY` to the same base64-encoded 32-byte key on the API and worker. Keep this key in your deployment secret store. Parcelis uses it to encrypt saved PayPal client secrets.

Set `NEXTAUTH_URL` to the public Parcelis origin. Live mode requires HTTPS. In sandbox, use a public HTTPS URL that PayPal can reach.

Configure credentials for each organization in **Settings → Invoicing → Connected Accounts**. Select **Add Gateway**, then choose **PayPal**. Enter the mode, client ID, client secret, partner merchant ID, partner attribution ID, and webhook ID from the same PayPal app. Leave the secret blank when editing to keep the saved value.

In **Connection**, enter a **Friendly name** to label the gateway in Parcelis. Clear the field and save to restore the default PayPal label. In **Settings**, choose which payment methods to offer. You can turn off PayPal wallet funding and still offer eligible Venmo or card payments.

An invoice needs at least one eligible payment method to create a payment link or start a new payment from an existing link. For example, enabling only Venmo makes online payment available for eligible USD invoices.

Register the webhook URL shown in the drawer in your PayPal app and subscribe to these events:

- `MERCHANT.ONBOARDING.COMPLETED`
- `MERCHANT.PARTNER-CONSENT.REVOKED`
- `CHECKOUT.ORDER.APPROVED`
- `PAYMENT.CAPTURE.PENDING`
- `PAYMENT.CAPTURE.COMPLETED`
- `PAYMENT.CAPTURE.DECLINED` or `PAYMENT.CAPTURE.DENIED` where available
- `PAYMENT.CAPTURE.REFUNDED`
- `PAYMENT.CAPTURE.REVERSED`

Use a separate Parcelis test installation for sandbox payments. Configure sandbox and live apps separately.

## Optional environment overrides

A nonempty value overrides the corresponding saved setting for every organization.

| Variable | Overrides |
| --- | --- |
| `PAYPAL_ENVIRONMENT` | Mode. Use `sandbox`, `live`, or `disabled`. |
| `PAYPAL_CLIENT_ID` | Platform REST app client ID. |
| `PAYPAL_CLIENT_SECRET` | Platform REST app client secret. |
| `PAYPAL_PARTNER_MERCHANT_ID` | Platform PayPal merchant ID. |
| `PAYPAL_PARTNER_ATTRIBUTION_ID` | Platform PayPal attribution ID. |
| `PAYPAL_WEBHOOK_ID` | Webhook ID from the same PayPal app. |
| `PAYPAL_ENABLE_CARDS` | Expanded Checkout with `true` or `false`. |

For separately deployed workers, pass through any overrides for mode, client ID, client secret, and partner attribution ID. The worker reads saved organization credentials for payment reconciliation.

## Connect an organization

As an organization owner or administrator, open **Settings → Invoicing → Connected Accounts**.

1. Select **Add Gateway** and choose **PayPal**.
2. Select **Continue to PayPal** and grant PayPal permissions.
3. Use the PayPal row actions to **Refresh status** or resume a pending setup.

Each organization can connect one PayPal gateway. To enable cards, onboard with Expanded Checkout enabled and complete PayPal’s business account and card review requirements.

Use **Archive** to retain the gateway in the table, or **Delete** to remove it. Both actions stop new payments through that gateway and preserve invoice payment history. After reconnecting, create new payment links for open invoices.

## Invoice payment lifecycle

When staff initiates online payment collection, Parcelis:

1. Creates a secure payment link bound to the invoice recipient and gateway context.
2. Creates a payment attempt for tenant checkout.
3. Reserves invoice balance during capture-sensitive phases.
4. Finalizes invoice payment records transactionally after capture.
5. Applies refunds and reversals through webhook/reconciliation adjustments.

If capture or webhook sequencing is delayed, the reconciliation worker retries unresolved attempts until terminal state or expiration.

## Operator workflow

From invoice details, operators can:

- Generate a payment link in **Make a Payment**
- Copy and share the tenant payment URL (`/pay/:token`)
- Use **Check PayPal status** when a payment needs recovery
- Monitor pending/managed PayPal activity in payment history

See [Income Dashboard](/docs/income-dashboard#manage-an-invoice) for invoice action details.
