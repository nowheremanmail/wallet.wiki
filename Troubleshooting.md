# Troubleshooting

## I have forgotten my master password

**There is no way to recover it, and no way to recover your data without it.**

This is not a policy that can be waived. Your master password is never stored — only a
verifier that costs as much to test as the encryption key itself — and the key is
derived from the password. Without it there is nothing to try. The developer, Apple and
Microsoft are all equally unable to help.

If biometric unlock is still working on a device, that device is holding your master
password in its Keychain and can still open the wallet. Before you change anything about
that device's Face ID or Touch ID enrolment — which would invalidate the stored
credential — unlock it, and either write the password down somewhere safe or change it
to something you will remember, in **Settings › Change password**.

## The "stronger encryption" prompt does not appear

Check **About › Diagnostics**. If it says `needs upgrade: yes` but `would offer now: no`,
the prompt is being suppressed — declining hides it for seven days.

Either **Settings › Update now**, which ignores the deferral, or **Reset the "not now"
reminder** in Diagnostics.

If it says `needs upgrade: no`, your wallet is already on the current encryption and
there is nothing to do.

## The upgrade failed

Your wallet is untouched — the original is never removed until the replacement is built
and verified. Try again from **Settings › Update now**.

If it keeps failing, send the contents of **About › Diagnostics** (there is a share
button) to info@nowhereman.eu along with what the error said.

## Restore says the backup is not valid

The file was rejected because it is not a wallet Wallet can safely open: corrupted in
transit, not a wallet file, or written by a newer version of the app than the one you are
restoring with. Your existing wallet has not been changed.

If the backup came from a newer version, update this app first.

## My password does not work after restoring

A backup is encrypted with the master password that was current **when it was made**.
If you have changed your password since, the older password is the one that opens it.

## Face ID stopped working

Adding or removing a face or fingerprint deliberately invalidates the stored credential.
Unlock with your master password once and it is stored again.

If you turned biometric unlock off, the stored password was deleted; turning it back on
stores it again after your next successful unlock.

## Backup or sign-in fails

- Check the device is online.
- Sign out and in again from **Settings › Backup or restore › Live account**.
- If Microsoft reports it cannot find the folder, run a **Backup** first — that is what
  creates it.

## Search does not find a value inside a card

Working as intended. Search covers card names, groups and field labels, and
deliberately never indexes field values — an index of your secrets would be a copy of
them outside the encryption. Search for the card, then open it.

## Still stuck

info@nowhereman.eu. **About › Diagnostics** has a share button, and its contents help a
great deal. Never include your master password in a support message.
