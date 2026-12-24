# KeyVault

A compact, offline-first password manager designed to run from a USB drive in a modern browser.

**Status: early prototype (milestone 1).** This has not been independently security-audited. Test it with dummy credentials first; do not rely on it as your only password store yet.

## Features

- Single-file browser application; no build step or external dependencies.
- AES-256-GCM authenticated encryption using the Web Crypto API.
- PBKDF2-HMAC-SHA-256 key derivation with a random 128-bit salt and 600,000 iterations.
- Fresh random 96-bit AES-GCM nonce for each save.
- Add, edit, delete, search and copy account credentials.
- Password generator using cryptographic randomness.
- Open an encrypted `.kv` file and download an encrypted backup.
- Inactivity lock.

## Use

1. Download `KeyVault.html` and open it in a current browser with Web Crypto support.
2. Create a strong, unique master passphrase (at least 12 characters; longer is better).
3. Add accounts.
4. Select **Vault & security → Download encrypted vault** to save `vault.kv`.
5. Later, choose **Open existing .kv file** and enter the same master password.
6. After making changes, download the updated encrypted vault again.

## Important limitations

- Changes are not silently written to the vault file. Download a fresh encrypted `.kv` after edits; otherwise those edits are lost when the page closes or locks.
- Clipboard contents may remain in the system clipboard after copying.
- Browser clipboard permissions vary. HTTPS or localhost is recommended.
- Keep multiple backups of the encrypted vault. Losing the master password means the data cannot be recovered.
- This prototype has not had a professional security audit. Do not use it for high-value credentials until it has been independently reviewed and tested.
- Never commit personal `.kv` files, master passwords, or real credentials to GitHub.

## Security design

The master password is used with PBKDF2-HMAC-SHA-256 to derive a non-exportable AES-256-GCM key. The downloaded file contains the format version, KDF parameters, salt, nonce, and ciphertext. AES-GCM authentication detects incorrect passwords and tampering.

## License

GNU General Public License v3.0. See [LICENSE](LICENSE).
