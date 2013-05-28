Cryptographic hash functions compute a fixed length string, the message digest.
Even a small change in the input data should produce a large change in the
digest, and it is 'very difficult' to create two messages with the same digest.

A cryptographic hash can be used for checking the integrity of data, but there
is no secret involved in the hashing, so anyone can create the hash of a given
message.

![Hash function diagram](https://github.com/cryptosphere/rbnacl/blob/master/images/hash.png?raw=true)

## Code Example

``` ruby
# compute the SHA-256 digest of the message.
Crypto::Hash.sha256(message)
#=> "..." # a string of bytes.

# compute the SHA-512 digest of the message and hex-encode it.
Crypto::Hash.sha512(message, :hex)
#=> "ab67..." # a string of hexidecimal bytes.

# compute the Blake2b digest of a message
Crypto::Hash.blake2b(message)
#=> "..." # a string of bytes.
```