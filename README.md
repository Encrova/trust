# Trust and security

We say what our servers can see.

How we protect the people who use our products, what our servers can see, and how to tell us about a security issue.

> This is a copy of [encrova.com/trust](https://encrova.com/trust). If the two ever differ, the website is the reference.

## What we protect and how

**End-to-end encryption, always on.** In Hidenc, the messages, photos, documents and voice messages you send, and your calls, are end-to-end encrypted in every chat and group. In Hidenc Vault, files, notes, voice notes and everything that describes them (names, folders, tags, thumbnails and locations) are encrypted on the phone before they are uploaded.

**Keys that stay with you.** A Hidenc account is 12 words created on your phone. Those words and your private keys are kept in the phone's secure storage and are never sent to us. We will never ask for them.

**No personal data to sign up.** We do not ask for your phone number, your email, your address book or your location.

**No third-party ads, no data sales.** Neither app shows third-party ads or sells data.

## What we can and cannot see

To run a service, some information has to reach our servers. Because we never hold your keys, we cannot open your messages or your vault, and we cannot recover them if every key is lost.

### Hidenc

To run the service, our servers know your alias, your HID code, the public address of your Hidenc account, and when you signed up and were last active; your profile photo and description, if you add them; your contacts in Hidenc, and your contact requests and group invitations; and your groups, with their names, photos, members and admins, including the automatic notices that say who joined or left.

They see who sends each message or calls whom, and when; the kind of message; how many are unread; and the size of the encrypted files. They also hold your public encryption keys; the platform, language, app version and notification token of each device you use, and whether you accept product news; sign-in errors; and any reports you send. If you use the on-chain features, they see the details of those transfers: the addresses, the asset, the amount, the fee and the status.

Like any online service, our servers receive the IP address of each connection. We don't keep your IP address in our databases. Our providers' technical logs keep it for a limited time.

They cannot read the messages, photos, documents and voice messages you send, or listen to your calls: all of these are end-to-end encrypted. Message previews in notifications travel as an encrypted block that our servers cannot read, and are decrypted on your device.

The app shows no third-party ads, and we use no advertising trackers or third-party analytics services. On Android, scanning QR codes uses a Google component that, according to Google, sends it technical data about how it performs, but not what you scan.

### Hidenc Vault

Our servers cannot read what is in your vault, but they do see some information about it: a random vault identifier; the public address of your Hidenc account; the public keys and type of the sign-in methods you add, and when each was added and last used; the number, size and date of the encrypted files; when the vault was created, the storage you use, your plan, its expiry date and the purchase reference; and technical data: the IP address of each request, kept in server logs for up to 30 days, and your device's notification token, language, platform and app version, and whether you accept product news. We also keep totals that identify no one.

File contents, names, folders, tags, thumbnails, locations, your 12 words and your private keys stay out of reach.

The app shows no third-party ads, and we use no advertising trackers or third-party analytics services. On Android, scanning documents uses a Google component that, according to Google, sends it technical data about how it performs, but not what you scan.

## Where data is stored

**Hidenc Vault.** Encrypted files are stored on Cloudflare R2 under its European Union jurisdiction. Vault data and server functions run on Google Firebase and Google Cloud in the European Union. The sign-in service, Firebase Authentication, runs in the United States.

**Hidenc.** Encrypted messages and files are stored on Google Firebase.

## Report a security issue

Found a vulnerability? Write to report@encrova.com. Tell us what you found and how to reproduce it, and please give us time to fix it before making it public. We will reply and keep you posted while we work on it. See also our [security policy](https://github.com/Encrova/.github/blob/main/SECURITY.md).

## Product security and privacy

- [Hidenc security](https://hidenc.com/messenger/security)
- [Hidenc Vault security](https://hidenc.com/vault/security)
- [Hidenc Vault privacy policy](https://hidenc.com/vault/privacy)
- [encrova.com privacy policy](https://encrova.com/privacy)

---

Encrova Holding Limited · Hong Kong · [encrova.com](https://encrova.com)
