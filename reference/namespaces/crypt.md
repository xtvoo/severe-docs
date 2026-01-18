# crypt

## Functions

### random
```lua
function crypt.random(length: number): string
```
Generates a random byte buffer of the given length. Returns a string of raw bytes.

### random_deterministic
```lua
function crypt.random_deterministic(length: number, seed: string): string
```
Generates a deterministic random buffer of given length using seed (32 bytes).

### sha256
```lua
function crypt.hash.sha256(message: string): string
```
Computes the SHA-256 hash of the message. Returns a string of 32 bytes.

### sha512
```lua
function crypt.hash.sha512(message: string): string
```
Computes the SHA-512 hash of the message. Returns a string of 64 bytes.

### blake2b
Computes the BLAKE2b hash of the message.

### pwhash
Derives a key from the password using Argon2id.

### pwhash_str
Hashes the password into a safe string for storage.

### pwhash_str_verify
Verifies the password against the hash.

### seal
Encrypts the plaintext using symmetric encryption with XSalsa20-Poly1305.

### open
Decrypts the ciphertext using symmetric decryption with XSalsa20-Poly1305.

### encrypt
Encrypts the plaintext using AEAD XChaCha20-Poly1305.

### decrypt
Decrypts the ciphertext using AEAD XChaCha20-Poly1305.

### keypair
Generates a Curve25519 keypair.

### encrypt (Asymmetric)
Encrypts the message using public and secret keys.

### decrypt (Asymmetric)
Decrypts the ciphertext using public and secret keys.

### seal (Asymmetric)
Anonymously seals the message for the receiver’s public key.

### seal_open
Opens the sealed message using the receiver’s public and secret keys.

### beforenm
Computes a shared key from public and secret keys for reuse.

### keypair (Signing)
Generates an Ed25519 signing keypair.

### sign
Signs the message with the secret key.

### open (Signing)
Verifies and extracts the message from the signed message.

### detached
Creates a detached signature for the message.

### verify_detached
Verifies the detached signature against the message and public key.

### encode
Base64 encodes the raw string.

### decode
Base64 decodes the string.

### sha256 (HMAC)
Computes HMAC-SHA256 of the message with the key.

### sha512 (HMAC)
Computes HMAC-SHA512 of the message with the key.

### hkdf_sha256
Performs HKDF-SHA256 key derivation.
