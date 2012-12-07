The output format will begin with a version nibble so that if the data format changes we can identify old file formats. The second nibble identifies the cryptor. A given cryptor identifies a complete set of configuration options. Cryptor 0 is `AES256Cryptor`. This packs a lot of data into a little space.

All data in network order (big-endian).

## Format for Cryptor 0 (`AES256Cryptor`)

    | version/cryptor | options | encryptionSalt | HMACSalt |  IV   | ... ciphertext ... |   HMAC   |
    |        0        |    1    |      2-9       |  10-17   | 18-33 | <-      ...     -> | n-32 - n |

Overhead = 66 bytes.

* version (1 byte): Data format version. Always 1. (RNCryptor 1.x used 0 here.)
* options (1 byte): Reserved. Always 0. Planned option: `compressed`.
* encryptionSalt (8 bytes)
* HMACSalt (8 bytes)
* IV (16 bytes)
* ciphertext (variable) -- Encrypted with CTR mode in v1.x, CBC mode in 2.0.
* HMAC (32 bytes)

### Details

EncryptionKey = PKBDF2(encryptionSalt, 10k iterations, password)

HMACKey = PKBDF2(HMACSalt, 10k iterations, password)

As of v2, ciphertext is AES-CBC encrypted using the given IV and the EncryptionKey (above).

HMAC is generated using the ciphertext and the HMACKey (above).

# Future thoughts

This is yet-another-ad-hoc format. I am considering switching to CMS (RFC5652+RFC6476). This would add significant code, however, and add significantly to the size of the encrypted message. I currently encode all the parameters in a single bit ("0" which means "use the settings for `AES256Cryptor`"). CMS would take quite a bit more than that. But it would also be much more future-proof and interoperable.