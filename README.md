# Nova STK Push (WooCommerce M-Pesa STK Push)

![WordPress](https://img.shields.io/badge/WordPress-6.0%2B-21759B)
![PHP](https://img.shields.io/badge/PHP-7.4%2B-777BB4)
![WooCommerce](https://img.shields.io/badge/WooCommerce-7.0%2B-96588A)
![License](https://img.shields.io/badge/License-GPL--2.0--or--later-3DA639)
![Status](https://img.shields.io/badge/Status-Active-2E7D32)

Nova STK Push integrates Safaricom Daraja STK Push with WooCommerce. It sends payment prompts to customers, receives callbacks, and updates orders automatically. It also includes a background poller to recover payments if callbacks are delayed or missed.

If WooCommerce is not installed or active, the plugin still exposes the settings page so you can configure credentials ahead of time. Payment processing only works when WooCommerce is active.

## 1. Features

- Safaricom Daraja STK Push (Lipa Na M-Pesa Online)
- Callback handling via WordPress REST API
- Automatic order updates on success or failure
- Background polling fallback (every 2 minutes)
- Admin logs for requests and callbacks
- Log retention cleanup (default: 2 days)
- Works in WooCommerce mode or settings-only mode

## 2. Requirements

- WordPress 6.0+
- PHP 7.4+
- WooCommerce 7.0+ (required for payments)
- HTTPS public callback URL

## 3. Installation

1. Upload `nova-stk-push.zip` in WordPress Admin:
   `Plugins` -> `Add New` -> `Upload Plugin`.
2. Activate `Nova STK Push`.
3. Go to `Nova M-Pesa` in the admin menu and configure settings.

## 4. Configuration

Open `Nova M-Pesa` -> `Settings` and configure:

- Consumer Key and Consumer Secret (Daraja app credentials)
- Business Shortcode
- Shortcode Type (Paybill or Till)
- Till Number (PartyB) for Buy Goods
- Lipa Na M-Pesa Passkey
- Callback URL
- Test phone (sandbox)
- Enable background polling (fallback)

The plugin stores settings in `woocommerce_nova_mpesa_stk_settings`.

### Callback URL

Your callback URL is automatically generated:

- `https://yoursite.com/wp-json/nova-mpesa/v1/callback`

This must be public and HTTPS. Register it in your Daraja app.

## 5. Usage (WooCommerce)

1. Enable the payment gateway in WooCommerce.
2. Customers choose M-Pesa at checkout.
3. STK prompt is sent to the customer phone.
4. On success, the order is marked paid and moved to `processing` (or `completed` if configured).

## 6. Background Polling Behavior

The poller runs every 2 minutes for `on-hold` M-Pesa orders. It is a fallback if the callback is delayed or missed.

Defaults:

- Poll interval: 2 minutes
- Max attempts: 10
- Max window: 60 minutes
- `ResultCode` missing or `-1`: keep polling until limits
- Non-zero and not `-1`: mark order failed and stop polling

You can disable polling in settings if callbacks are fully reliable.

## 7. Logs and Retention

The plugin logs every request and callback to a custom table:

- `{prefix}nova_mpesa_logs`

Logs are viewable under `Nova M-Pesa` -> `Logs`.

Retention cleanup:

- Logs older than 2 days are deleted automatically by a daily cron job.

## 8. Settings-Only Mode (No WooCommerce)

If WooCommerce is not active, the plugin still shows the `Nova M-Pesa` settings page so you can configure credentials. Payment processing will not run until WooCommerce is installed and activated.

## 9. Troubleshooting

- No callbacks received:
  - Ensure callback URL is public and HTTPS.
  - Check Daraja portal callback logs.
  - Confirm your server allows inbound traffic to `/wp-json/nova-mpesa/v1/callback`.

- Repeated failure logs:
  - Confirm credentials and shortcode type.
  - Ensure correct passkey for the environment.
  - Disable polling if callbacks are reliable.

- STK prompt not received:
  - Check phone format (254XXXXXXXXX).
  - Ensure correct shortcode and environment settings.

## 10. Development Notes

Main components:

- `nova-stk-push.php` - plugin bootstrap
- `includes/class-nova-stk-gateway.php` - WooCommerce payment gateway
- `includes/class-nova-mpesa-api.php` - Daraja API client
- `includes/class-nova-callback-handler.php` - callback REST endpoint
- `includes/class-nova-stk-push.php` - core hooks + polling
- `includes/class-nova-logger.php` - DB logging
- `admin/` - settings + logs UI

## 11. Support

This is an open source project and collaboration is welcome.

Author: Rowney Ouma  
Email: novamarketingdon@gmail.com
# Nova-STK-Push-WooCommerce-M-Pesa-STK-Push-
