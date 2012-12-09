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

As of v2, ciphertext is AES-256-CBC encrypted using the given IV and the EncryptionKey (above).

HMAC is generated using the ciphertext and the HMACKey (above) and the SHA-256 PRF.

# Porting to other languages

## PHP

See http://stackoverflow.com/questions/13000843/retrieve-iv-from-rncryptor-aes-256-header-in-php/13022502#13022502

## Other Languages

I'm often asked about how to use this format in other languages. First, remember that if your current format has a non-random IV (or no IV), no salt, and no HMAC, then it's (a) insecure and (b) incompatible. You will need the following procedure (this is roughly the procedure you should be using for *any* secure use of AES; it is not specific to RNCryptor):

### Encryption

1. Generate a random encryption salt
1. Generate the encryption key using PBKDF2 (see your language docs for how to call this). Pass the password as a string, the random encryption salt, and 10,000 iterations.
1. Generate a random HMAC salt
1. Generate the HMAC key using PBKDF2 (see your language docs for how to call this). Pass the password as a string, the random HMAC salt, and 10,000 iterations.
1. Generate a random IV
1. Encrypt the data using the encryption key (above), the IV (above), AES-256, and the CBC mode. This is the default mode for almost all AES encryption libraries.
1. Pass your ciphertext to an HMAC function, along with the HMAC key (above), and the PRF "SHA-256" (see your library's docs for what the names of the PRF functions are; this might also be called "SHA-2, 256-bits").

Put these elements together in the format given above.

### Decryption

1. Pull apart the pieces as described in the data format.
1. Generate the encryption key using PBKDF2 (see your language docs for how to call this). Pass the password as a string, the given encryption salt, and 10,000 iterations.
1. Generate the HMAC key using PBKDF2 (see your language docs for how to call this). Pass the password as a string, the given HMAC salt, and 10,000 iterations.
1. Decrypt the data using the encryption key (above), the given IV, AES-256, and the CBC mode. This is the default mode for almost all AES encryption libraries.
1. Pass your ciphertext to an HMAC function, along with the HMAC key (above), and the PRF "SHA-256" (see your library's docs for what the names of the PRF functions are; this might also be called "SHA-2, 256-bits"). Verify that your result matches the result in the message you were sent.

# Future thoughts

This is yet-another-ad-hoc format. I am considering switching to CMS (RFC5652+RFC6476). This would add significant code, however, and add significantly to the size of the encrypted message. I currently encode all the parameters in a single bit ("0" which means "use the settings for `AES256Cryptor`"). CMS would take quite a bit more than that. But it would also be much more future-proof and interoperable.