# Dealing with "duplicate directory" errors

## Quick intro

```
** ERROR: Listen detected a duplicate directory being watched! **
```

This means you told Listen to watch the same directory more than once, which
makes no sense technically - and although it's "convenient" to expect Listen to
"deal with this", it's not as easy as it seems.


## What ignoring this may cause:

- hanging, crashes
- slowness, heavy CPU usage, even when idle
- no events fired or wrong events fired
- duplicate or confusing events

## The correct solution

### Recommended / best solution

Since it makes no sense technically to watch the same physical directory,
watch only the directories you care about (e.g.  either symlinked folders
or folders with the real directories, but not both).

NOTE: If you are using Listen through some other application (like Guard,
Compass, Jekyll, Vagrant), check the documentation on selecting watched
directories (e.g. Guard has a `-w` option, Compass allows you to specify
multiple input/output directories, rerun has `-d`, etc.). File an issue in those projects if
necessary.

IMPORTANT: Listen's `:ignore` and `:ignore!` options DO NOT HELP here (see:
https://github.com/guard/listen/issues/274)

### Workaround if your project structure prevents side-stepping the error

"If it isn't broken, don't upgrade"

If you're ok with multiple directories being watched multiple times, and you
just "want to get rid of this error no matter what", you can lock the version
to `2.7.12`, which may work reliably enough.

Here's how to do this properly in your Gemfile:
```ruby
gem 'listen', '~>2.7.12' # which prevents 2.8 and greater from being used
```

If 2.8 fixes issues which 2.7 doesn't have, please open an issue mentioning "backporting to 2.7" and describe the issue you have.

### Other workarounds

If possible, you can reorganize your project to side-step the error.

Here are a few tricks you could consider:

- move directories you're not interested in outside your watched directory and update the symlinks
- split your project into smaller components/gems and watch each project separately
- run multiple instances of the application using Listen
- physically make a copy of folders and rsync/synchronize their directories
- create a directory with symlinks to other directories and just watch that directory instead
- create a directory with symlinks to files you want to edit, and watch the physical directory
- on Linux, use mount bind instead of symlinks

### Before you get angry or frustrated ...

This has been a tough choice and what people "expect" is actually very complex
and time consuming to implement.

Listen is doing an incredible job of making *very* different backends work "similarly".

Unfortunately, Listen doesn't have full control of the filesystems or operation
systems is supports. Neither is Listen actively developed.

If you want to really blame someone, blame Apple for their FSevent
implementation, which makes Listen so complex.

Also, as the sole current maintainer, I work on Linux exclusively, so I'd
appreciate any extra effort and information if you have issues on OSX or
Windows.

There are lots of ideas on how to make listen "better", except all of them are
potentially MASSIVE time-sinks.


### "I want to help"

Feel free to submit pull request and open issues for feature requests to deal
with this (given they don't exist already).

Feel free to help make the documentation better (and shorter). Seriously - I
can't emphasize how grateful I am for any documentation improvements which
potentially replace lengthy discussions and repeated questions.

Anything that saves contributors time spent on tickets, explanations and
debugging can be better spent on making Listen "smarter" than it already is.

If you're a software developer, feel free to browse the open issues, ask for
questions, explanations - anything that could help you squash a bug or
implement some more "intelligence" working across supported platforms.
