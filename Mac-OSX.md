The simplest way to install Listen is to use [Bundler](http://bundler.io/).

Example `Gemfile`:

```ruby
source 'https://rubygems.org'

gem 'listen', '~> 2.7' # this prevents upgrading to 3.x

# if on OS X < 10.9, add this:
# gem 'rb-fsevent', '<= 0.9.4'
```

Next:

```bash
# Install or update gems:
$ bundle install
# … or:
$ bundle update
```

