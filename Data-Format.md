The output format will begin with a version nibble so that if the data format changes we can identify old file formats. The second nibble identifies the cryptor. A given cryptor identifies a complete set of configuration options. Cryptor 0 is `AES256Cryptor`. This packs a lot of data into a little space.

All data in network order (big-endian).

## Format for Cryptor 0 (`AES256Cryptor`)

    | version/cryptor | options | encryptionSalt | HMACSalt |  IV   | ... ciphertext ... |   HMAC   |
    |        0        |    1    |      2-9       |  10-17   | 18-33 | <-      ...     -> | n-32 - n |

Overhead = 66 bytes.

* version (1 byte): Data format version. Currently 2.
* options (1 byte): bit 0 - uses password
* encryptionSalt (8 bytes): iff option includes "uses password"
* HMACSalt (8 bytes): iff options includes "uses password"
* IV (16 bytes)
* ciphertext (variable) -- Encrypted with CTR mode in v1.x, CBC mode in 2.0.
* HMAC (32 bytes)

### Details

EncryptionKey = PKBDF2(encryptionSalt, 10k iterations, password)

HMACKey = PKBDF2(HMACSalt, 10k iterations, password)

As of v2, ciphertext is AES-256-CBC encrypted using the given IV and the EncryptionKey (above).

HMAC is computed over entire message prior to the HMAC (header + ciphertext). The PRF is SHA-256.

# Implementations of this format

Below are implementations of the RNCryptor format in other languages.

* ANSI C (targeted at microcontrollers, 128-bit encryption): [MGCryptor](https://github.com/megabri/MGCryptor)
* Java: [JNCryptor](http://code.google.com/p/jncryptor/) 
* PHP: (incomplete) See https://github.com/rnapier/RNCryptor/tree/master/php

## Basic information on implementing this format in other languages

I'm often asked about how to use this format in other languages. First, remember that if your current format has a non-random IV (or no IV), no salt, and no HMAC, then it's (a) insecure and (b) incompatible. You will need the following procedure (this is roughly the procedure you should be using for *any* secure use of AES; it is not specific to RNCryptor):

### Encryption

1. Generate a random encryption salt
1. Generate the encryption key using PBKDF2 (see your language docs for how to call this). Pass the password as a string, the random encryption salt, and 10,000 iterations.
1. Generate a random HMAC salt
1. Generate the HMAC key using PBKDF2 (see your language docs for how to call this). Pass the password as a string, the random HMAC salt, and 10,000 iterations.
1. Generate a random IV
1. Encrypt the data using the encryption key (above), the IV (above), AES-256, and the CBC mode. This is the default mode for almost all AES encryption libraries.
1. Pass your header and ciphertext to an HMAC function, along with the HMAC key (above), and the PRF "SHA-256" (see your library's docs for what the names of the PRF functions are; this might also be called "SHA-2, 256-bits").

Put these elements together in the format given above.

### Decryption

1. Pull apart the pieces as described in the data format.
1. Generate the encryption key using PBKDF2 (see your language docs for how to call this). Pass the password as a string, the given encryption salt, and 10,000 iterations.
1. Generate the HMAC key using PBKDF2 (see your language docs for how to call this). Pass the password as a string, the given HMAC salt, and 10,000 iterations.
1. Decrypt the data using the encryption key (above), the given IV, AES-256, and the CBC mode. This is the default mode for almost all AES encryption libraries.
1. Pass your header and ciphertext to an HMAC function, along with the HMAC key (above), and the PRF "SHA-256" (see your library's docs for what the names of the PRF functions are; this might also be called "SHA-2, 256-bits"). Verify that your result matches the result in the message you were sent.

# Future thoughts

This is yet-another-ad-hoc format. I am considering switching to CMS (RFC5652+RFC6476). This would add significant code, however, and add significantly to the size of the encrypted message. I currently encode all the parameters in a single bit ("0" which means "use the settings for `AES256Cryptor`"). CMS would take quite a bit more than that. But it would also be much more future-proof and interoperable. I've also considered the [aescrypt](http://aescrypt.com) format, which is pretty good, but doesn't support PBKDF2. It also has some minor vulnerabilities that are difficult to resolve due to backward compatibility concerns.