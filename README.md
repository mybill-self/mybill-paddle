# Paddle for MyBill

Cards, PayPal, Apple Pay and Google Pay through Paddle Billing as merchant of record, with signed webhooks.

This is the official Paddle payment gateway for [MyBill](https://mybill.com.bd), the self-hosted billing and hosting-automation platform. Install it from **Admin → App Store** inside MyBill; you do not need to download anything by hand.

- Paddle website: https://www.paddle.com
- Paddle API documentation: https://developer.paddle.com/api-reference/overview

## What it does

- Signed webhook notifications

## Supported currencies

USD, EUR, GBP, JPY, AUD, CAD, CHF, HKD, SGD, SEK, ARS, BRL, CLP, CNY, COP, CZK, DKK, HUF, ILS, INR, KRW, MXN, NOK, NZD, PEN, PLN, RUB, THB, TRY, TWD, UAH, VND and ZAR

## Installing

1. In MyBill, open **Admin → App Store**.
2. Find **Paddle** and press **Install**.
3. Enter your admin password to confirm.
4. Configure it under the matching Setup page and enter the Paddle credentials below.

## Configuration

### Settings this integration needs

| Setting | Type | Required |
| --- | --- | --- |
| API Key | password | Yes |
| Client-side Token | text | Yes |
| Webhook Secret Key | password | Yes |
| Tax category | select | No |
| Sales tax | select | No |

- **API Key** — Paddle > Developer tools > Authentication. Needs transaction read and write. Use a sandbox key (pdl_sdbx_) in test mode.
- **Client-side Token** — Paddle > Developer tools > Authentication > Client-side tokens. Opens the Paddle checkout on your site.
- **Webhook Secret Key** — Add a notification destination for transaction.completed and transaction.paid pointing to {site}/webhooks/paddle, then paste its secret key (pdl_ntfset_).
- **Tax category** — Must be approved on your Paddle account.
- **Sales tax** — Included: the customer pays exactly the invoice total. Otherwise Paddle may add tax on top.

## Requirements

- MyBill 1.0.61 or newer
- A licensed MyBill installation

## Version

Current release: **1.0.0**. See [CHANGELOG.md](CHANGELOG.md) and the [Releases](https://github.com/mybill-self/mybill-paddle/releases) page.

## Support

This package is maintained by the MyBill team. For help, see https://mybill.com.bd or contact MyBill support.

## Licence

Proprietary. The published package is distributed in encoded form and requires a valid MyBill licence to run. All rights reserved.
