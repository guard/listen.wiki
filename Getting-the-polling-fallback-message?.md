If you see:

> Listen will be polling for changes. …

This means the Listen gem can’t find an optimized adapter. Typically this is caused by:

1. You’re on Windows and [WDM gem](https://rubygems.org/gems/wdm) isn’t installed.
1. You’re running the app without [Bundler](http://bundler.io/) or [RubyGems](https://rubygems.org/).
1. Using [Sass](http://sass-lang.com/) which includes an ancient (the “dinosaur” type of ancient) version of the Listen gem.

Possible solutions:

1. Suppress the message by using the `:force_polling` option. Or, you could just ignore the message since it’s harmless.
1. Windows users: [Install the WDM gem](https://github.com/Maher4Ever/wdm#installation).
1. Upgrade Ruby (use [RubyInstaller](http://rubyinstaller.org/) for Windows or [RVM](https://rvm.io/)/[rbenv](http://rbenv.org/) for Mac) and [RubyGems](https://rubygems.org/pages/download).
1. Run your apps using [Bundler](http://bundler.io/#getting-started).
1. Sass users: Install the latest version of Listen and try again.

#### Simplified [Bundler](http://bundler.io/#getting-started) and [Sass](http://sass-lang.com/) example

1. Create a `Gemfile` with these lines:

 ```ruby
source 'https://rubygems.org'
gem 'listen', '~> 2.8'
gem 'sass'
```

1. Next, use Bundler to update gems:

 ```bash
$ bundle update
$ bundle exec sass --watch # ... or whatever app is using Listen.
```