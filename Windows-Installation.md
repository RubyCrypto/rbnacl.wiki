Here are instructions for using RbNaCl on Windows:

* Download pre-built library of `libsodium` from https://download.libsodium.org/libsodium/releases/ e.g. `libsodium-1.0.3-msvc.zip`
* Extract pre-built library of `libsodium` from the .zip file
* Install `RbNaCl`: `gem install rbnacl`
* Load `RbNaCl` like this:

```ruby
# Set libsodium gem path.
::RBNACL_LIBSODIUM_GEM_LIB_PATH = "d:/downloads/libsodium-1.0.3-msvc/Win32/Release/v120/dynamic/libsodium.dll"

# Should not throw any errors
require 'rbnacl'

# Use RbNaCl as you would normally
```