[Tiếng Việt](vi.md)

# DiarySeal: Private Journal — Privacy policy

Effective date: 2026-11-28
Developer: the DiarySeal developer, as shown on the app's Google Play page
Contact: the developer email address listed on the DiarySeal Google Play page

DiarySeal is an offline journal. The app has no internet permission, no account, no ads, no analytics and no crash reporting. The developer receives none of your journal data.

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

Data leaves the device only when you create a backup or an export and choose where to save it. Android's file picker hands the file to the storage location you pick, such as a folder on the phone or a cloud storage app like Google Drive. DiarySeal itself does not send anything over the network.

| Data | Sent to | Why | Encrypted in transit |
|---|---|---|---|
| Backup format metadata and encrypted payload | The storage location you choose | Let you restore your journal later or on another device | The backup content is encrypted with your passphrase before it leaves DiarySeal. Transfer is handled by your storage provider. |
| Entry ID, text and timestamps | Inside an encrypted backup, or inside a readable export, at the location you choose | Keep a copy you control | Encrypted inside backups. Readable exports are not encrypted by DiarySeal. |
| Selected original image bytes, embedded metadata and attachment association | Inside a backup or readable export at the location you choose | Keep your photos with their entries | Same as above. Original photos may contain metadata such as the capture date or location. |
| Readable export archive | The location you choose, or wherever you later move it | Give you your journal in an open format | Not encrypted by DiarySeal. Anyone who can open the file can read it. |

If you save to a cloud storage app, that provider's own privacy policy applies to the stored file. DiarySeal never receives your provider account or password.

## Third-party services

None. DiarySeal contains no third-party analytics, advertising, crash-reporting or sign-in SDKs.

## Keeping and deleting your data

Your journal stays on your device until you delete entries, clear the app's storage in Android settings or uninstall the app. Uninstalling removes the encrypted journal and its keys. Backups and exports you saved elsewhere stay there until you delete them yourself. The developer holds no copy of your data, so there is nothing for the developer to delete. Contact the developer at the email on the Google Play page with any question.

## Children

DiarySeal is not directed at children under 13.

## Changes

We will update this page when the app's data use changes; the effective date above shows the latest version.
