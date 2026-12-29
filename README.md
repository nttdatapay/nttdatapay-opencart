# NTT DATA Payment Services for OpenCart (OTSv2)

Payment extension for OpenCart 4.1 using the OTSv2 `ORDER_API`.

## Payment flow

1. The customer clicks **Confirm Order** at checkout.
2. The extension requests an OAuth2 access token (merchant ID and client secret).
3. It encrypts the order with AES-256-GCM and posts it to the Order API.
4. The returned `orderId` opens AtomCheckout as `atomTokenId`.
5. The gateway posts `encData` back to the store. The extension decrypts it, checks the order, merchant and amount, and updates the order status. Status code `OTS0000` means paid.

## Requirements

- OpenCart 4.1.x (developed against 4.1.0.4)
- PHP 8.1 or later with `curl`, `openssl` and `zip`
- Merchant ID, client secret, product ID, API URLs and encryption keys from NTT DATA Payment Services
- The INR currency

## Install

1. Build the package: `php build.php` creates `dist/nttdatapay.ocmod.zip`. Keep that file name; OpenCart uses it as the extension folder name.
2. Admin > Extensions > Installer: upload the zip, then click **Install** on its row.
3. Admin > Extensions > Extensions > Payments: click **Install** on *NTT DATA Payment Services (OTSv2)*, then **Edit**.
4. Enter your credentials and URLs, set Status to on, and save.

## Store settings

- **Currency:** add INR under System > Localisation > Currencies. The payment method is shown only when the customer's currency is INR.
- **Mobile number:** under System > Settings > your store > Option, enable and require Telephone. The gateway needs it.

## Upgrading from the previous kit

The previous kit used the `AUTH` API and was copied into `extension/opencart`. Uninstall it under Payments and delete its `nttdatapay` files from that folder. Request and response hash keys are no longer used.

## Going live

- Get the production OAuth URL, Order API URL, Checkout JS URL and keys, and set Mode to **Production**.
- Serve the store over HTTPS.
- Turn Debug Log off.

## Troubleshooting

Errors are written to `system/storage/logs/nttdatapay.log`.

| Symptom | Check |
|---|---|
| Payment method not shown | Currency is INR, status is on, geo zone matches |
| `Connection failed: SSL certificate problem` | `curl.cainfo` in `php.ini` points to a current CA bundle |
| `HTTP 401` | Merchant ID and client secret |
| `Decryption failed` | Request and response keys are correct and not swapped |
| `Amount mismatch` | The order total changed after checkout started |
