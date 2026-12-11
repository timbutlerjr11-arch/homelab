# LAB-004 | Encryption and Digital Signatures

| | |
| --- | --- |
| **Category** | Cryptography |
| **Platform** | Local (macOS Terminal) |
| **Security+ concepts** | Integrity, confidentiality and asymmetric cryptography |
| **Date** | December 11, 2026 |

## Objective

Use separate sender and recipient RSA key pairs to sign a test message, detect tampering, and encrypt and decrypt the message locally.

## Tools and Environment

- macOS Terminal
- LibreSSL 3.3.6

## Technical Findings

| Test | What I did | Observed result |
| --- | --- | --- |
| Sign and verify | Signed `message.txt` with the sender's private key using RSA and SHA-256, then verified it with the sender's public key. | Created a 256-byte `message.sig`. Verification returned `Verified OK`. |
| Detect tampering | Changed `$25` to `$250` in a copy and ran verification with the original signature and sender's public key. | `Verification Failure` |
| Encrypt | Encrypted the original message with the recipient's public key using RSA-OAEP. | Created `message.enc`, a 256-byte encrypted file. |
| Decrypt and compare | Decrypted with the recipient's private key and compared the result with the original using `cmp`. | Recovered `Approved amount: $25` and confirmed an `Exact match`. |

## Key Concepts

- Integrity
- Confidentiality
- Asymmetric cryptography
- RSA key pairs
- Digital signatures with SHA-256
- RSA-OAEP encryption

## Skills Demonstrated

- Signing a file and verifying the signature
- Detecting tampering through a failed verification
- Encrypting with a public key and decrypting with the matching private key
- Confirming a byte-for-byte match with `cmp`

## Reflection

Signing let me check whether the note had changed. The sender's private key created the signature, and the sender's public key verified it. Changing the amount caused verification to fail.

Encryption kept the note private. I used the recipient's public key to encrypt it and the recipient's private key to recover it. The byte-for-byte comparison confirmed I got the original file back.

---

[Back to Home Lab](../../README.md)
