# Paddle integration reference

Package version 1.0.0. Part of [MyBill](https://mybill.com.bd).

## Module contract

- Kind: payment gateway
- Slug: `paddle`
- Class: `Modules\PaymentGateways\Paddle\PaddleGateway`
- Installed path: `modules/payment-gateways/paddle/PaddleGateway.php`

## Features

- `webhooks` — signed webhook notifications

## Settings

- `api_key` (password), required — API Key. Paddle > Developer tools > Authentication. Needs transaction read and write. Use a sandbox key (pdl_sdbx_) in test mode.
- `client_token` (text), required — Client-side Token. Paddle > Developer tools > Authentication > Client-side tokens. Opens the Paddle checkout on your site.
- `webhook_secret` (password), required — Webhook Secret Key. Add a notification destination for transaction.completed and transaction.paid pointing to {site}/webhooks/paddle, then paste its secret key (pdl_ntfset_).
- `tax_category` (select) — Tax category. Must be approved on your Paddle account.
- `tax_mode` (select) — Sales tax. Included: the customer pays exactly the invoice total. Otherwise Paddle may add tax on top.

## Installing

Install this integration from **Admin → App Store** in MyBill. The App Store verifies the package signature and checksum, extracts it, runs a smoke test and rolls back automatically if anything fails.
