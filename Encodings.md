`Crypto::Encoder` provides the RbNaCl encoding system.

RbNaCl supports a simple pluggable system for serializing messages in different
string encoding formats. Formats are identified as symbols and are typically
passed as the last argument to functions dealing with instantiating keys,
encrypting/decrypting, or signing messages.

For example, you can generate a `Crypto::SigningKey` and serialize it as hex:

```ruby
hex_key = Crypto::SigningKey.generate.to_s(:hex)
```

Then you can later decode it from hex:

```ruby
signing_key = Crypto::SigningKey.new(hex_key, :hex)
```

All components throughout RbNaCl are able to input and output both keys and
ciphertexts in a variety of encodings using this system.

The following formats are built-in:

* **:raw**: serialization as raw bytes with no additional string encoding
* **:hex**: serializes bytes as hexadecimal. Commonly used but relatively long
* **:base32**: (requires the base32 gem) URL-safe and relatively compact
* **:base64**: highly compact but not URL-safe

Below is an example of how to define an encoder. This is a hex encoder:

```ruby
class HexEncoder < Crypto::Encoder
  register :hex

  # Encode a message as hexadecimal
  def encode(bytes)
    bytes.to_s.unpack("H*").first
  end

  # Decode a message from hexadecimal
  def decode(hex)
    [hex.to_s].pack("H*")
  end
end
```

#### Base32 support

Base32 encoding is pretty neat! It's relatively compact, easy on the eyes,
and URL-safe! A serialized Base32 key looks like this:

`txga6qsakmupaibzbout62qpsk647qwdn22fo73wte52pzgvvsya`

To use Base32, add the following to your Gemfile:

```ruby
gem 'rbnacl'
gem 'base32'
```

And require the following in your project:

```ruby
require 'rbnacl'
require 'rbnacl/encoders/base32'
```