# Privacy Policy

**Wallet Full** for iPhone and iPad, **Wallet Full** and **Wallet Lite** for Android, and
**Wallet full** and **Wallet lite** for Windows.
Last updated: September 2026.

## The short version

Wallet is where *you* keep your own sensitive information. It is stored on your
device, encrypted with a master password only you know. None of it is sent to the
developer, and there is no account to create and no server to sign in to.

It leaves your device only as a backup, and always still encrypted: to your own
Microsoft OneDrive when you ask for one, and on Android also in the phone's own backup to
your Google account, if you have that turned on.

## Who is responsible

David Galindo, Barcelona, Spain.
Contact: info@nowhereman.eu

## What you store, and what we collect

You can store anything you like in Wallet: card and account numbers, PINs,
passwords, passport, licence and social security numbers, notes, and photographs of
documents.

**The developer does not collect, receive, transmit or have any access to any of it.**
That list describes what the app is *for*, not information gathered about you. It is
written to your device and encrypted there.

We collect no analytics, no usage statistics, no crash reports, no advertising
identifiers, and no personal data of any kind. The app contains no third-party
analytics, tracking or advertising code.

The one thing the app sends anywhere on your behalf, apart from a backup you ask for, is
the Microsoft account you sign in with to use OneDrive — see below. It goes to Microsoft,
not to the developer. Google Play's data safety section lists that email address or phone
number as collected, because Google counts anything an app transmits.

## How your data is protected

Card names, every field value and both card photographs are encrypted with
AES-256-GCM. The encryption key is derived from your master password using 600,000
iterations of PBKDF2-SHA256 with a random salt unique to your wallet.

Your master password itself is never stored. What is stored is a verifier derived from
the same expensive computation, so checking a guess costs an attacker as much as
attacking the key.

Because the encryption is authenticated, a wallet file that has been tampered with or
corrupted is refused rather than silently decoded.

Some information is stored unencrypted inside the wallet file: the group names you
choose, the names of card types, and the *labels* of fields — but not their values.
Timestamps, the number of records, and which records have photographs are also visible
to anyone with the file.

**If you forget your master password, nobody can recover your data — not the
developer, not Apple, not Microsoft.**

## Backup to OneDrive (full version only)

If you choose to back up, the app:

- asks you to sign in to your Microsoft account, using Microsoft's own sign-in screen.
  Your account's email address or phone number and your Microsoft password are entered
  there and go to Microsoft; the app never sees the password. On Android that screen
  opens inside the app when no suitable browser is installed;
- requests permission to read and write files in your OneDrive (`Files.ReadWrite`) and
  to read your basic profile (`User.Read`);
- creates a folder named `wallet` in your OneDrive and uploads a copy of your wallet
  file to it.

That copy is encrypted with your master password before it leaves your device.
Microsoft stores the file but cannot read its contents, and neither can the developer.
Files in your OneDrive are governed by your agreement with Microsoft and by Microsoft's
privacy statement.

Stored locally on your device for this feature: the signed-in account — an identifier
and its user name, which is the email address or phone number you signed in with and
which Settings shows — and Microsoft's authentication token cache. Signing out removes
them. The developer never receives any of it.

Backup is optional. If you never use it, nothing from the app goes to OneDrive.

## Android's own backup

On Android, the system's automatic backup includes the wallet file, still encrypted with
your master password, if you have backup to your Google account or device-to-device
transfer turned on. Google's terms apply to that backup. Nothing else from the app is
included, and the key for fingerprint or face unlock never leaves the device.

## Biometric unlock

**iPhone and iPad.** If you turn on Face ID or Touch ID, your master password is stored
in the iOS Keychain, protected so that it can only be released after a successful
biometric check on that device, and only while the device is unlocked. It is not
included in device backups and does not sync to other devices. Enrolling a new face or
fingerprint invalidates it.

Biometric data itself never leaves Apple's Secure Enclave and is never available to the
app. Turning biometric unlock off deletes the stored password.

**Android.** If you turn on fingerprint or face unlock, the key that opens your wallet is
encrypted with a key held in the Android Keystore, which the system releases only after
a strong biometric check on that device, each time. Enrolling a new fingerprint or face
invalidates it, and turning the feature off deletes it. Biometric data itself is handled
by Android and never reaches the app.

## Clipboard

Copying a value places it only on the clipboard of the device you are using. On iPhone
and iPad it is not shared with your other Apple devices, and it is removed a short time
afterwards. On Android it is marked as sensitive, so the system does not show it in
clipboard previews, and it is cleared after 30 seconds for a password and 90 seconds for
anything else.

## Purchases

On iPhone and iPad the full version is sold through Apple's In-App Purchase. Apple
handles the payment; the developer receives no card or payment details. Whether you are
entitled to the full version is checked with Apple.

On Android, Wallet Lite sells the full version through Google Play Billing, on the same
terms: Google handles the payment, the developer receives no card or payment details,
and your entitlement is checked with Google Play.

## Retention and deletion

Your data stays on your device until you delete it. Deleting the app removes the wallet
file and the stored biometric credential. On Android, a copy in your Google account's
device backup is kept or removed according to Google's backup settings.

A backup in your OneDrive stays there until you delete it, which you can do from
OneDrive at any time.

On iPhone and iPad, the app keeps a temporary copy of your previous wallet after a
password change or an encryption upgrade, so there is a way back if the new file will
not open. It is deleted
automatically once the new wallet has opened successfully several times.

## Children

Wallet is not directed at children, and the developer collects no information from
anyone.

## Changes

If this policy changes, the updated version will be published on this page with a new
date.

## Contact

info@nowhereman.eu — David Galindo, Barcelona, Spain.
