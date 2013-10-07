* [[Frequently Asked Questions]] about RbNaCl
* [[Projects Using RbNaCl]]

## Easier-to-Use Cryptography*
### [[Secret-key Encryption]]

Think of SecretBox like a safe: you can put information inside of
it, and anyone with the combination can open it.

* **RDoc**: Authenticated secret-key encryption: [RbNaCl::SecretBox][secretbox] (alias to [RbNaCl::SecretBoxes::XSalsa20Poly1305][secretbox]) 

### [[Public-key Encryption]]

Box works similarly to GPG: anyone can publish a public key, and if you have someone's public key, you can put messages into the box, but once closed, only the holder of the private key can open it. 

* [Crypto::Box][box]: Authenticated public-key encryption
* [Crypto::PrivateKey][privatekey]: Private keys for Crypto::Box
* [Crypto::PublicKey][publickey]: Public keys for Crypto::Box

### [[Digital Signatures]]

In the real world, signatures help uniquely identify people because
everyone's signature is unique. Digital signatures work similarly in
that they are unique to holders of a private key, but unlike real
world signatures, digital signatures are unforgeable.

* [Crypto::SigningKey][signingkey]: Create digital signatures
* [Crypto::VerifyKey][verifykey]: Verify digital signatures

### [[HMAC]]

HMAC provides hash-based [message authentication codes]((http://en.wikipedia.org/wiki/Message_authentication_code), the symmetric equivalent to digital signatures. Anyone who knows a particular secret value can use that value to generate MACs or verify the authenticity of a MAC for a given message.

* [Crypto::HMAC::SHA256][hmacsha256]: Create 256-bit MACs with SHA256
* [Crypto::HMAC::SHA512256][hmacsha512256]: Create 256-bit MACs with SHA512

### [[Hash Functions]]

Cryptographic hash functions compute a secure, fixed-length output from an arbitrarily long input. These functions are designed to keep the actual data being hashed confidential.

* [Crypto::Hash][hash]: Compute SHA256/512 and Blake2b digests

## Power-User Cryptography

### [[Scalar Multiplication]]

* [Crypto::Point][point]: Raw access to NaCl's Curve25519 elliptic curve cryptography

### [[One-time Authentication]]

* Raw access to the Poly1305 one-time MAC function used by [Crypto::Box][box] and [Crypto::SecretBox][secretbox] to authenticate messages

## Support Features

### [[Encoding System|Encoders]]

RbNaCl supports serializing keys and other values in a variety of different formats, including hex, base32, and base64.

### [[Utilities]]

Miscellaneous features which can be used in conjunction with the cryptographic features:

* Random number generation
* Constant-time string comparison

### [[Travis CI support]]

Learn how to test your RbNaCl projects under Travis CI

---

*NOTE: crypto is really, really, really, really, really hard

[secretbox]: http://rubydoc.info/github/cryptosphere/rbnacl/RbNaCl/SecretBoxes/XSalsa20Poly1305
[box]: http://rubydoc.info/github/cryptosphere/rbnacl/master/Crypto/Box
[privatekey]: http://rubydoc.info/github/cryptosphere/rbnacl/master/Crypto/PrivateKey
[publickey]: http://rubydoc.info/github/cryptosphere/rbnacl/master/Crypto/PublicKey
[signingkey]: http://rubydoc.info/github/cryptosphere/rbnacl/master/Crypto/SigningKey
[verifykey]: http://rubydoc.info/github/cryptosphere/rbnacl/master/Crypto/VerifyKey
[hmacsha256]: http://rubydoc.info/github/cryptosphere/rbnacl/master/Crypto/HMAC/SHA256
[hmacsha512256]:http://rubydoc.info/github/cryptosphere/rbnacl/master/Crypto/HMAC/SHA512256
[hash]: http://rubydoc.info/github/cryptosphere/rbnacl/master/Crypto/Hash
[point]: http://rubydoc.info/github/cryptosphere/rbnacl/master/Crypto/Point