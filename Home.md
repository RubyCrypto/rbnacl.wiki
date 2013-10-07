* [[Frequently Asked Questions]] about RbNaCl
* [[Projects Using RbNaCl]]

## Easier-to-Use Cryptography*
### [[Secret-key Encryption]]

Think of SecretBox like a safe: you can put information inside of
it, and anyone with the combination can open it.

**RDoc**:
* [RbNaCl::SecretBox][secretbox] (alias to [RbNaCl::SecretBoxes::XSalsa20Poly1305][secretbox]) 

### [[Public-key Encryption]]

Box works similarly to GPG: anyone can publish a public key, and if you have someone's public key, you can put messages into the box, but once closed, only the holder of the private key can open it. 

**RDoc**:
* [RbNaCl::Box][box]: Authenticated public-key encryption
* [RbNaCl::PrivateKey][privatekey]: Private keys for RbNaCl::Box
* [RbNaCl::PublicKey][publickey]: Public keys for RbNaCl::Box

### [[Digital Signatures]]

In the real world, signatures help uniquely identify people because
everyone's signature is unique. Digital signatures work similarly in
that they are unique to holders of a private key, but unlike real
world signatures, digital signatures are unforgeable.

**RDoc**:
* [RbNaCl::SigningKey][signingkey]: Create digital signatures
* [RbNaCl::VerifyKey][verifykey]: Verify digital signatures

### [[HMAC]]

HMAC provides hash-based [message authentication codes]((http://en.wikipedia.org/wiki/Message_authentication_code), the symmetric equivalent to digital signatures. Anyone who knows a particular secret value can use that value to generate MACs or verify the authenticity of a MAC for a given message.

**RDoc**:
* [RbNaCl::HMAC::SHA256][hmacsha256]: Create 256-bit MACs with SHA256
* [RbNaCl::HMAC::SHA512256][hmacsha512256]: Create 256-bit MACs with SHA512

### [[Hash Functions]]

Cryptographic hash functions compute a secure, fixed-length output from an arbitrarily long input. These functions are designed to keep the actual data being hashed confidential.

**RDoc**:
* [RbNaCl::Hash][hash]: Compute SHA256/512 and Blake2b digests

## Power-User Cryptography

### [[Scalar Multiplication]]

**RDoc**:
* [RbNaCl::GroupElement][point]: Raw access to NaCl's Curve25519 elliptic curve cryptography

### [[One-time Authentication]]

* Raw access to the Poly1305 one-time MAC function used by [RbNaCl::Box][box] and [RbNaCl::SecretBox][secretbox] to authenticate messages

## Additional Features

### [[Utilities]]

Miscellaneous features which can be used in conjunction with the cryptographic features:

* Random number generation
* Constant-time string comparison

### [[Travis CI support]]

Learn how to test your RbNaCl projects under Travis CI

---

*NOTE: crypto is really, really, really, really, really hard

[secretbox]: http://rubydoc.info/github/cryptosphere/rbnacl/RbNaCl/SecretBoxes/XSalsa20Poly1305
[box]: http://rubydoc.info/github/cryptosphere/rbnacl/RbNaCl/Boxes/Curve25519XSalsa20Poly1305
[privatekey]: http://rubydoc.info/github/cryptosphere/rbnacl/RbNaCl/Boxes/Curve25519XSalsa20Poly1305/PrivateKey
[publickey]: http://rubydoc.info/github/cryptosphere/rbnacl/RbNaCl/Boxes/Curve25519XSalsa20Poly1305/PublicKey
[signingkey]: http://rubydoc.info/github/cryptosphere/rbnacl/master/Crypto/SigningKey
[verifykey]: http://rubydoc.info/github/cryptosphere/rbnacl/master/Crypto/VerifyKey
[hmacsha256]: http://rubydoc.info/github/cryptosphere/rbnacl/master/Crypto/HMAC/SHA256
[hmacsha512256]:http://rubydoc.info/github/cryptosphere/rbnacl/master/Crypto/HMAC/SHA512256
[hash]: http://rubydoc.info/github/cryptosphere/rbnacl/master/Crypto/Hash
[point]: http://rubydoc.info/github/cryptosphere/rbnacl/master/Crypto/Point