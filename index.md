[Tiếng Việt](vi.md)

# DiarySeal: Private Journal — Privacy policy

Effective date: 2026-12-03
Developer: the DiarySeal developer, as shown on the app's Google Play page
Contact: 88luan@gmail.com

DiarySeal stores your journal on your device. The developer does not receive journal entries or attachments. DiarySeal has no app account, ads or separate analytics or crash-reporting SDK. Versions with DiarySeal Pro use the subscription services described below.

## What the app stores on your device

| Data | Why |
|---|---|
| Entry ID, text and timestamps | Show, edit and order your entries. Stored in an encrypted database on the device. |
| Selected original image bytes, embedded metadata and attachment association | Keep the photo you chose with its entry. Stored encrypted on the device. |
| PIN verifier, device-bound keys, lock settings and biometric result | Protect access to the journal. Keys stay in Android Keystore. DiarySeal never receives your fingerprint or face data. |
| Backup passphrase | Encrypt or open a backup. It is held in memory only while the operation runs and is never stored. |
| Local operation history, last successful backup name and time | Tell you when you last made a backup on this device. |
| Temporary file handles, import staging and local preferences | Finish a backup, restore or export and remember display settings. Working files are deleted afterwards. |

## What leaves your device

Journal files leave your device only when you direct a backup or export to the location you choose. Android's file picker hands the file to that location, such as a folder on the phone or a cloud storage app like Google Drive.

| Data | Sent to | Why | Encrypted in transit |
|---|---|---|---|
| Backup format metadata and encrypted payload | The storage location you choose | Let you restore your journal later or on another device | The backup content is encrypted with your passphrase before it leaves DiarySeal. Transfer is handled by your storage provider. |
| Entry ID, text and timestamps | Inside an encrypted backup, or inside a readable export, at the location you choose | Keep a copy you control | Encrypted inside backups. Readable exports are not encrypted by DiarySeal. |
| Selected original image bytes, embedded metadata and attachment association | Inside a backup or readable export at the location you choose | Keep your photos with their entries | Same as above. Original photos may contain metadata such as the capture date or location. |
| Formatting structure, tag IDs and names, and entry-to-tag associations | The location you choose for the backup or readable export | Preserve formatting and organization | Encrypted inside backups. DiarySeal does not encrypt readable exports. |
| Ordered photo IDs, positions, association, metadata and original bytes | The location you choose for the backup or readable export | Preserve the original images and gallery order | Encrypted inside backups. DiarySeal does not encrypt readable exports. |
| Readable export archive | The location you choose, or wherever you later move it | Give you your journal in an open format | Not encrypted by DiarySeal. Anyone who can open the file can read it. |

If you save to a cloud storage app, that provider's own privacy policy applies to the stored file. DiarySeal never receives your provider account or password.

## Third-party services

Versions with Pro use Google Play Billing for offers, checkout, renewal, cancellation and purchase restoration. Google Play handles payment details. DiarySeal does not receive your card details.

Play product, base plan and offer identifiers, purchase token, status and purchase history are used to show offers, verify or restore access, and acknowledge eligible purchases. DiarySeal sends the purchase token, relevant product information, an app-install identifier, a public key and signed verification requests to its verifier over HTTPS. The private key remains in Android Keystore. The verifier checks the purchase against Google Play and uses this data to operate subscriptions and prevent abuse. The verifier does not receive your journal, backup, PIN or biometric data.

The Google Play Billing library sends Billing API operations, response and diagnostic events to Google. The diagnostics can include event timing, app and device build information, language and regional configuration, and network or carrier information. Billing can check for purchases when the app returns to the foreground, including if you use Free. Google handles this SDK data under its own policies.

Google Cloud Run, Firestore and Cloud Logging host and operate the DiarySeal verifier. Cloud request logs contain technical information such as the IP address, user agent, request path, status and timing. The verifier puts purchase and installation information in the encrypted request body and excludes those values from application logs. General Cloud Run request logs are retained for 30 days under the current configuration.

## Keeping and deleting your data

Your journal stays on your device until you delete entries, clear the app's storage in Android settings or uninstall the app. Uninstalling removes the encrypted journal and its keys. Backups and exports you saved elsewhere stay there until you delete them yourself. The developer holds no copy of your journal.

For versions with Pro, the verifier retains your app-install registration while it is in use. The verifier encrypts purchase tokens while acknowledgement is pending and erases them when that work settles or its deadline passes. A keyed acknowledgement record can remain for up to 30 days after settlement. A keyed record used to recognize a revoked subscription can remain for up to 400 days.

To request deletion of the developer's verification data:

1. Email 88luan@gmail.com with the subject **DiarySeal data deletion**. State whether you want to delete your installation registration, purchase verification records, or both.
2. For installation deletion, open **Settings > DiarySeal Pro > Purchase data support** and share the displayed installation ID. For purchase deletion, give the matching Google Play order ID from your receipt.
3. Support sends a one-time challenge. Enter it in **Purchase data support**, select the button for the requested scope, and reply with the generated proof. Do not send your purchase token, journal, PIN or password.

Installation deletion removes the registration and its verification nonces. Purchase deletion removes the matching verifier records, subject to the acknowledgement deadline for an outstanding purchase. A short-lived marker prevents pending requests from recreating deleted records. Cloud infrastructure logs expire under their own retention rules. Google Play manages your Play records and subscription separately. If you restore an eligible purchase again, DiarySeal can create new verification records.

## Children

DiarySeal is not directed at children under 13.

## Changes

We will update this page when the app's data use changes; the effective date above shows the latest version.
