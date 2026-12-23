<img width="200" alt="Aster" src="https://raw.githubusercontent.com/Aster-Privacy/.github/main/profile/aster_logo.png" />

# Aster

Aster builds end-to-end encrypted email, calendar, and privacy apps that keep your communication private and free from censorship.

- **[Aster Mail](https://aster.me/mail)** - end-to-end encrypted email, with post-quantum protection between Aster accounts
- **[Aster Calendar](https://aster.me/calendar)** - end-to-end encrypted calendar, in beta
- **[Aster Messages](https://play.google.com/store/apps/details?id=org.astermail.messages)** - private, ad-free SMS and MMS app for Android, in beta
- **[Aster Bridge](https://aster.me/bridge)** - desktop bridge that connects IMAP, POP, and SMTP mail clients to Aster Mail
- **[Aster Send](https://github.com/Aster-Privacy/Aster-Send)** - command-line tool that sends email through any SMTP server

## Open source

Aster's application code is open source under [AGPL v3](https://www.gnu.org/licenses/agpl-3.0.en.html). The code for [Aster Messages](https://github.com/Aster-Privacy/Aster-Messages) is public too. If you find a problem, open an issue. If you want to fix one, open a pull request.

## Security and encryption

Mail between Aster accounts is encrypted and decrypted on your device. It uses a Signal-inspired protocol (X3DH and Double Ratchet). With compatible apps and keys, the handshake adds ML-KEM-768 for post-quantum key exchange. Older sessions, OpenPGP delivery, and the OpenPGP copy of each attachment key use classical encryption. Mail to external recipients uses Ed25519 OpenPGP with Curve25519 encryption subkeys when the recipient publishes a key, and your keys are portable and work with any OpenPGP client. Mail that arrives from outside Aster without OpenPGP encryption reaches our servers readable, and we encrypt it with your public key as soon as it arrives.

Aster encrypts as much as mail delivery allows. Routing data such as sender and recipient addresses and timestamps stays visible to our servers. Encrypted data includes:

- Subject lines
- Contacts
- Folder structure
- Search indices
- Message content
- Attachment data

## Contributing

We welcome feedback and contributions of all kinds. Read our [contributing guide](https://github.com/Aster-Privacy/.github/blob/main/CONTRIBUTING.md) and [code of conduct](https://github.com/Aster-Privacy/.github/blob/main/CODE_OF_CONDUCT.md) to get started.

## Community

- [Discord](https://discord.gg/asterprivacy)
- [X](https://x.com/AsterPrivacy)
- [Reddit](https://www.reddit.com/r/AsterPrivacy/)
