Cryptography often depends on your ability to create secure numbers, but doing that correctly is surprisingly hard! RbNaCl tries to get that right for you, by using [/dev/urandom](http://sockpuppet.org/blog/2014/02/25/safely-generate-random-numbers/) on Unix-based operating systems and [CryptGenRandom](https://en.wikipedia.org/wiki/CryptGenRandom) on Windows.

## Example

```ruby
# random strings
RbNaCl::Random.random_bytes(32)
#=> 32 bytes of randomness, from the OS
```