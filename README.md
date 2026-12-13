# Trust and security

We say what our servers can see.

How we protect the people who use our products, what our servers can see, and how to tell us about a security issue.

> This is a copy of [encrova.com/trust](https://encrova.com/trust). If the two ever differ, the website is the reference.

## What we protect and how

**End-to-end encryption, always on.** In Hidenc, the messages, photos, documents and voice messages you send, and your calls, are end-to-end encrypted in every chat and group. In Hidenc Vault, files, notes, voice notes and everything that describes them (names, folders, tags, thumbnails and locations) are encrypted on the phone before they are uploaded.

**Keys that stay with you.** A Hidenc account is 12 words created on your phone. Those words and your private keys are kept in the phone's secure storage and are never sent to us. We will never ask for them.

**No personal data to sign up.** We do not ask for your phone number, your email, your address book or your location.

**No ads, no data sales.** Neither app shows ads or sells data, and neither includes third-party analytics or tracking tools.

## What we can and cannot see

To run a service, some information has to reach our servers. We publish exactly what it is. Because we never hold your keys, we cannot open your messages or your vault, and we cannot recover them if every key is lost.

### Hidenc

To deliver messages and connect calls, our servers know your alias, your HID code and your account's public address; the contacts you add in the app; which accounts are in a conversation or call, and when; and the installations where your account is open (platform, language, app version and notification token). For transfers made from the app, they also see the addresses, amount, asset and transaction hash, which are public on the TRON network anyway; any note you add stays encrypted. They do not see what is said or sent in your chats. Notifications travel encrypted and are opened on your phone.

### Hidenc Vault

A random vault identifier, the public address of your Hidenc account, the public keys of the sign-in methods you add and when each was last used, the creation date, the storage you use and your plan. Never the contents or names of your files.

## Where data is stored

**Hidenc Vault.** Encrypted files are stored on Cloudflare R2 under its European Union jurisdiction. Vault data and server functions run on Google Firebase and Google Cloud in the European Union.

**Hidenc.** Encrypted messages and files are stored on Google Firebase.

## Report a security issue

Found a vulnerability? Write to report@encrova.com. Tell us what you found and how to reproduce it, and please give us time to fix it before making it public. We will reply and keep you posted while we work on it. See also our [security policy](https://github.com/encrova-holding/.github/blob/main/SECURITY.md).

## Product security and privacy

- [Hidenc security](https://hidenc.com/messenger/security)
- [Hidenc Vault security](https://hidenc.com/vault/security)
- [Hidenc Vault privacy policy](https://hidenc.com/vault/privacy)
- [encrova.com privacy policy](https://encrova.com/privacy)

---

Encrova Holding Limited · Hong Kong · [encrova.com](https://encrova.com)
