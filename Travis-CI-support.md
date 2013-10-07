To test your RbNaCl-based projects in the Travis CI environment, you will first need to install libsodium. Fortunately, RbNaCl ships with rake tasks you can use for this purpose.

Add the following to your Rakefile after adding RbNaCl to your Gemfile:

```ruby
require "rake/clean"
require "rbnacl/rake_tasks"

file "lib/libsodium.so" => :build_libsodium do
  cp $LIBSODIUM_PATH, "lib/libsodium.so"
end

task "ci:sodium" => "lib/libsodium.so"

task :ci => %w(ci:sodium spec)

CLEAN.add "lib/libsodium.*"
```

Then add the following to your .travis.yml:

```ruby
script: "LD_LIBRARY_PATH=lib bundle exec rake ci"
```