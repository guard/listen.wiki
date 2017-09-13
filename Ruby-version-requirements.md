### The problem: cannot install Listen due to Ruby/RubyDep gem dependencies

Sometimes, Listen cannot be installed because of your Ruby version.

Often, Travis builds for older Rubies fail because of Listen's dependencies.


### The best solution: Bundler should be able to install an older version of Listen automatically

This is still a bit of a work in progress in Bundler, but there's a good workaround for now:

https://github.com/bundler/bundler/pull/4651#issuecomment-235382389

In short, make sure to set a version of Ruby in your `Gemfile`.

On e.g. Travis, you may want to get the `Gemfile` to set the `ruby` to the current version of Ruby being run:

e.g. in your `Gemfile`:

(**NOTE: I haven't tested this. Update this wiki page if it's wrong.**)

```ruby
if ENV['CI']
  ruby RUBY_VERSION
else
  # TODO: read from the gemspec somehow? (Apparently Bundler will do that in Bundler 2.x)
  ruby File.read('.ruby-version') rescue RUBY_VERSION
end
```