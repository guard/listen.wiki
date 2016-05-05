# Quick solution: upgrade to Ruby 2.2 or Ruby 2.3 before using Listen

If that's not what you can or want to do, read on.


# Problems

- Travis build fails because it cannot install Listen X on Ruby version Y

- Listen 3.x depends on Ruby 2.2.X to get installed

- I cannot install Ruby X because my hosting provider / environment only supports Ruby Y

- "You broke SemVer!!!!!"


## Myth 1: that Ruby < 2.2 is "still officially supported"

Reality: support means fixing bugs. So fixing only security issues is not enough to consider it "support". And at the time of writing, the only supported (and not just "maintained") version of Ruby is: 2.2.

Officially upgrading to Ruby 2.2 or 2.3 is recommended. Not following the recommendations of the Ruby Core team seems "arrogant" or it's a serious business issue.

Solution: upgrade your version of Ruby to 2.2.4 at least (to avoid a serious vulnerability) and support/pressure hosting providers and package managers to offer a newer Ruby. (Or install one yourself using RVM or rbenv).

## Myth 2: that Ruby <= 2.2.2 should be "officially supported", even if it has vulnerabilities

Reality: all because hosting providers and package managers are behind what the Ruby Core team officially supports, doesn't mean the rest of the world has to adapt. And in the case of Listen, this is too expensive. It would take expensive dedicated CI hosting to run Listen's current suite of tests reliably. Also, Listen's integration tests make heavy use of (and heavily rely on) OS features, such as threads, CPU, timing, filesystem type and OS type. Such tests are extremely complex and time consuming to support.

Since listen is a generic library, to meet the "demands" of backward-compatibility it would take a build matrics of 11 types of "main" Ruby versions, 4 operating system types, 3 backend adapter modes and 3 configuration options to "officially" declare Listen compatible with all Rubies "still being used".

This currently means 33-66 hours (11 * 4 * 3 * 3 * 5m / 60m) of Travis building going on for every single pull request (!). Just so people can reliably use Listen on whatever production environment they pick.

Also, it's dangerous to declare support for a Ruby version that isn't extensively tested. At any time a security bugfix could accidentally use a Ruby 2.2 feature can can't be reliably tested for on Ruby 2.0 or Ruby 2.1 (due to costs mentioned). This means a security fix backported to Ruby 2.1 could break Ruby 2.0 installations. And people would only know in production.

Not mention people already expect "Ruby >= 1.9.3" to imply that Ruby 1.9.3 has been tested to work.

So the solution again is to upgrade Ruby. Anything else is a waste of time. (Unless justified by a compelling use cases, and "to fix a Travis build" is not a compelling use case affecting end users).

## Myth 3: that failing CI/Travis builds means SemVer rules were violated

(First, if you're even attempting to install Listen on Travis without actually listening for files during the Travis build or tests, you probably simply want Bundler to install gems on Travis with the `--without=development` options. That's because things like Listen, Guard, Pry, Spring, RuboCop, etc. likely aren't needed on CI/Travis).

Reality: builds have multiple steps, like installing build dependencies, configuring (for extensions) and building/testing. SemVer is only about public API and documentation (which is part of the API). SemVer does not say that build dependencies and API are the same thing. Ruby 2.2.X is a build dependency and a runtime dependency for Listen. 

So using newer versions of Listen on Travis builds for obsolete Rubies is just fooling around and pretending that the goal of SemVer is to always keep builds green and hold people accountable when they're not.

Yes, it's common expectation that SemVer assure builds will never break. But that doesn't mean it's a reasonable expectation.

In devops, it's actually expected that all failures should happen during provisioning - and not during production. So a broken Travis build due to failed dependencies is a good thing, because it shows that either dependencies need to be fixed, or the dependency manager needs to be improved.

Every Travis build relying on SemVer for selecting dependencies is flawed. SemVer is not for build dependencies - it's for API compatibility. Every Travis build is also "outdated" the moment a new version of any gem is released.

SemVer would only be broken is the API was backward incompatible without a major bump. And that's not the case.

A major bump wouldn't make sense even, because people using Ruby 2.3.1 and locking to 'Listen ~> 3.1' would no longer get any more bugfixes for that version of the API. Which means, dropping support for Ruby 1.9.3 requires that every 'Listen 3.x' user is FORCED (!) to upgrade to `Listen 4.x` for further bugfixes!

This stems from the fact, that it's unreasonable to support multiple Ruby APIs on the same codebase. (Ask the JRuby team about their experiences with this if you don't believe this is unreasonable).

The REAL reason the Travis build failed in this case is because: Bundler (or RubyGems) failed to resolve to an earlier version of Listen matching the given Ruby version.

Solution: treat SemVer as rules for API interfaces. If the API didn't changes, there's no need for a major version bump. So either remove Travis builds for older Rubies from your config, or lock to a specific minor of Listen (for potential future backported patches).

## Myth 4: that the Guard/Listen team refuses to support older version of Ruby

It's actually the opposite: in order to support older versions of Listen, we want to limit support to only those EXACT outdated versions of Ruby that have a strong business case behind them.

Requests for backports in Listen have never been rejected. Backporting branches can be created upon request. 

Releases happen often and frequently (basically, every bugfix gets a quick release to make sure no other user is affected without an update available).

The issue however is not to add the costs of support to a Ruby that isn't actually used or that can be upgraded without effort.

The goal is not to "support Travis builds" but to support users and remove friction to contributions (which is where all the bugfixing and "support" comes from, anyway).

## Myth 5: supporting older versions of Ruby is a reasonable request.

Reality: it's a very tall order. Especially for a complex project with no external funding. 

Currently, Listen has 11 "API versions" out there that users can lock to. This means anything from `Listen ~> 1.0` to `Listen `~> 3.1`. Yes, there are 11 released gem versions with different API versions.

This means that if Listen maintainers committed to making security releases available for every possible Listen version "in use", it would mean making 11 Listen releases with every security fix.

And that's not even "support", that's just security patches. For "support", versions would have to be tested. Across all Rubies, this would mean 11 x 33 hours = 363 hours of Travis builds running for every bugfix. Of course, that's assuming the bug affects all Listen versions and that it even can be backported.

This leaves 2 options: either lie to users that their Ruby/Listen combination is supported ... or tell them it isn't until it can be proved that it works without issues. I chose the latter, because there's at least a dialog, even if people are "angry" that "something stopped working". 

## Myth 6: preventing the installation of Listen on Ruby < 2.2 has a serious impact on users

Reality: It doesn't. If it does, it's a special situation (which needs to be reported in detail!) and something else needs to be changed. And the fix definitely won't be "allowing Listen to install on other Rubies". On a specific version of Ruby - maybe. But on "earlier Rubies" is completely unnecessary.

The error is self explanatory: you need Ruby >= 2.2.3 to install Listen >= 3.1. If they don't know how to deal with that problem, they need a tool to install a supported version of Listen. Or, Listen can simply be bundled with the given tool using Listen. Or, if the tool has to work on an earlier version of Ruby, it should lock to Listen's patch version number, e.g. `~> 3.0.5`.

The failure in installation actually means a projects dependencies are too relaxed. If upgrading Ruby is not possible in a given situation, all of the project's dependencies should be lock to accept only patch-level updates. (Otherwise it's almost setting things up to break very soon - no matter which library).

At some point, any library can "drop" support for an old Ruby version and bump the minor version number (which is correct according to SemVer). This means if you're project requires `foo` at `~> 2.1` and `2.2` drops support for Ruby 1.9.3 with just a note in the README (instead of "breakage" like Listen does), the project will crash during usage or on a production server.

Also, this kind of problem can be completely handled by e.g. a future version of RubyGems or Bundler, so this "breakage" can be automatically avoided. Meanwhile, there's no tool that will reliably detect accidentally using Ruby 2.2 features on Ruby 2.1.

The most important fact here: any issue "installing Listen" here can be resolved elegantly by maintainers and/or users themselves - without any code change in Listen.

The reason everyone is "surprised" is that maintainers often generally allow installing unsupported gem/Ruby combinations. Listen is too popular and too complex to debug to allow such "mistakes".

And so far, there hasn't been a single use case of anything going wrong on a production system. And not a single backport request was made - likely because none are even necessary.

# Solutions

## Upgrade Ruby

Upgrade MRI Ruby to at least 2.2.5 (to avoid known bugs) or at least 2.2.4 (to avoid vulnerabilities). JRuby 9.0.5.0 (2.2.3) is recommended due to frequent fixes for inconsistencies with Ruby.

If your Linux distribution doesn't come with such a version installed, look for custom sources. E.g. For Ubuntu, you might want to use this PPA: sudo apt-add-repository ppa:brightbox/ruby-ng and sudo apt-get install ruby2.2 (which currently will give you 2.2.4).

If you don't have control to upgrade an existing installation, you can install Ruby as a user using RVM or rbenv. Nag hosting providers and package maintainers to upgrade their versions of Ruby. Nag distro package maintainers to drop support for officially outdated Rubies.

## Lock to a specific patch-level of Listen

Once you do, closely observe Listen changelogs and releases for bugfixes. Request backporting of patches if you need them. If you need a patch for an older version of Listen, open an issue and provide the following:

1. Exact target version of Ruby (including patch number) so a Travis build can be set up.
2. The exact date (must be reasonable) when support for your backport can be dropped.
3. The exact target minor and patch level of Listen you want the patch to be based on.
4. The exact commits you want included.
5. A compelling business case explaining why upgrading your Ruby isn't possible.
6. A Travis script if your build needs a version of Ruby with custom patches.

## Help improve Bundler and RubyGems

Ideally, those tools should install an earlier version of Listen matching your version of Ruby. I'm not even sure if this is feasible.

## Help in the development of features in Listen

Listen needs and architecture overhaul. This will be very time consuming, so any time spent discussing or supporting backward-compatibility means depriving the community of new features and benefits. (Not just in the Listen project).

# Questions

If it's something specific to Listen, open a new issue if the same issue hasn't been covered/closed already.

If it's more related to versioning, checkout the docs and wiki for the [ruby_dep project](https://github.com/e2/ruby_dep).