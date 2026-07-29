# Backup and restore

*Full version.*

Wallet can keep an encrypted copy of your wallet in **your own Microsoft OneDrive**, and
restore it on another device.

## What is sent, and what is not

The file uploaded is your wallet, **already encrypted with your master password before
it leaves the device**. Microsoft stores it and cannot read it. Neither can the
developer — there is no server of ours involved at any point.

## Setting it up

1. **Settings › Backup or restore › Live account**, and sign in with Microsoft.
   The sign-in screen is Microsoft's own; Wallet never sees your Microsoft password.
2. Wallet asks for permission to read and write **files in your OneDrive**, and to read
   your **basic profile**.
3. It creates a folder named `wallet` in your OneDrive and puts the backup there.

## Backing up

**Settings › Backup or restore › Backup.** Each backup replaces the previous one, so
there is one current copy rather than a growing pile.

Settings shows when the last backup ran, and can warn you when you have not made one.

## Restoring

**Settings › Backup or restore › Restore.**

Before a downloaded file is allowed to replace your wallet, it is checked: that it is a
real, structurally sound database; that its schema is the one Wallet expects; that its
encryption version is one this app can read; that it carries a master-password verifier;
and that it has at least one card type. A file that fails any of these is rejected and
your wallet is untouched.

Your **outgoing wallet is also kept** as a recovery copy, and discarded once the
restored one has opened cleanly a few times.

Two things to expect after a restore:

- You will be asked to sign in again.
- **The password is the one the backup was made with.** If you changed your master
  password after that backup, the old password is what opens it.

## Between iPhone, iPad and Windows

The Windows app reads the same encrypted format. Back up on one, restore on the other.

Both apps must understand the wallet's encryption version. If one has been upgraded to a
newer format than the other, update the older app before restoring — a wallet from a
newer format is refused rather than misread. See [Encryption upgrade](Encryption-Upgrade).

## Keep your own copies too

An automated backup to one account is not a backup strategy. If you would be upset to
lose what is in Wallet, keep a copy somewhere else as well.
