# Security

## How your data is protected

Card names, every field value and both photographs are encrypted with **AES-256-GCM**.

The key comes from your master password through **600,000 iterations of
PBKDF2-SHA256**, with a **random salt unique to your wallet**. Two consequences worth
spelling out:

- Guessing passwords is slow by design. Each guess costs an attacker the same 600,000
  iterations it costs you once, when you unlock.
- Because the salt is unique to your wallet, no precomputed table helps, and every
  wallet has to be attacked separately.

Your master password itself is **never stored**. What is stored is a verifier taken from
the same expensive computation, so testing a guess against it costs exactly as much as
attacking the key. There is no cheap shortcut for checking whether a password is right.

The encryption is *authenticated*, which means a wallet file that has been altered or
corrupted is **refused** rather than quietly decoded into nonsense. That matters most
for a backup, which travels through storage you do not control.

## What is not encrypted

Being straight about this, because you may care:

- the **group names** you choose
- the **names of card types**
- the **labels** of fields — but never their values
- when cards were created, changed and last opened
- which cards are favourites
- how many cards there are, and which have photographs

So someone who obtained your wallet file could see that you have a card in a group
called "Bank" with a field labelled "PIN" — but not the card's name, not the PIN, and
not any photograph.

Encrypting those is planned. It changes the file format, so it has to happen on both
the iPhone and Windows apps at once.

## Locking

- Wallet locks itself after a period of inactivity you choose in **Settings**, from ten
  seconds to six minutes.
- It also locks the **moment the app leaves the screen**, so nothing is left visible in
  the app switcher.
- Locking genuinely tears down the decrypted data rather than covering it up.

## Face ID and Touch ID

Turn on biometric unlock and your master password is stored in the iOS Keychain,
protected so that:

- it is released only after a successful biometric check, enforced by the system rather
  than by the app;
- it never leaves the device and is not included in device backups;
- enrolling a new face or fingerprint **invalidates it**, and you will be asked for your
  master password again.

Your biometric data never leaves Apple's Secure Enclave and is never available to
Wallet. Turning biometric unlock off deletes the stored password.

## The clipboard

Copying a value puts it on the clipboard of that device only — it is not shared with
your other Apple devices — and it is removed a short time afterwards.

## Screenshots and sharing

Sharing a card asks before it does anything and shares only that card.

## What Wallet cannot protect you from

Encryption protects the file. It does not protect a device someone else is holding
while it is unlocked. If your device is lost or stolen, erase it remotely with **Find
My**.
