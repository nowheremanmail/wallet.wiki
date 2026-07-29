# Encryption upgrade

If your wallet was made by an older version, Wallet offers to re-encrypt it with the
current, stronger scheme. This page explains what that does and how to control it.

## Why

Wallets keep the encryption they were created with. An older wallet is not rebuilt just
because you installed a new version — so without this, an existing wallet would stay on
the weaker scheme forever.

What the upgrade changes:

| | Before | After |
|---|---|---|
| Cipher | AES-256-CBC, unauthenticated | **AES-256-GCM**, authenticated |
| Key iterations | 50,000 | **600,000** |
| Salt | One value shared by every install | **Random, unique to your wallet** |
| Password verifier | A single fast hash | **As expensive to attack as the key** |

## What happens

You are asked once after unlocking. If you accept:

1. A complete new wallet is built alongside the old one, re-encrypting every card.
2. A **copy of your existing wallet is kept**, in case the new one will not open.
3. The new wallet replaces the old one in a single step — either it is fully in place or
   the original still is. There is no halfway state.
4. You are asked to sign in again, because the app has to reopen the wallet.

**Your master password does not change.** Use the same one afterwards.

## The copy that is kept

Kept as `wallet_pre_v5.db` (or whichever version you came from), and **deleted
automatically after the upgraded wallet has opened cleanly three times**.

It is a complete copy of everything you have, under the *weaker* encryption, so keeping
it forever would undo much of the point. Three clean unlocks is the evidence that the
new wallet works.

## "Not now"

Declining hides the prompt **for seven days**, so a stray tap does not leave your
wallet on the older encryption permanently.

You do not have to wait. Either:

- **Settings › Update now** — always available while the wallet needs upgrading, and it
  ignores the seven days entirely. It asks for your master password, because rebuilding
  needs it.
- **About › Diagnostics › Reset the "not now" reminder** — clears the deferral so the
  next unlock asks again.

## If it fails

The original wallet is never removed until the replacement is built and checked, so a
failure leaves your wallet exactly as it was. You will see why it failed, and you can
try again from **Settings › Update now**.

## Checking the state

**About › Diagnostics** shows everything the decision depends on: which version your
wallet is on, which this app writes, whether an upgrade is needed, whether the prompt
is currently suppressed and until when, and whether a recovery copy is still being
kept. There is a share button, so it can be sent with a support message.
