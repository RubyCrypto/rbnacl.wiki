RbNaCl utilities provide, among other things, tools for securely comparing two strings in constant time. Here's an example which compares two 32-bit strings:

``` ruby
# constant time comparisons.
RbNaCl::Util.verify32(string_one, string_two)
#=> true/false.  See also verify16 
```