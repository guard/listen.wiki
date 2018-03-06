# Dealing with "duplicate directory" errors

```
** ERROR: directory is already being watched! **
```

If you are getting this error in your project, this page explains why this error appears, how to properly prevent the error in your project, and other possible ways to workaround the error.

## Why this error appears

This error protects and warns against potential crashes, confusion, and performance issues that may be caused by Listen's limited support for symbolic links within watched directories.

This error message was first added in Listen [v2.8.0](https://github.com/guard/listen/releases/tag/v2.8.0) by PR [#273](https://github.com/guard/listen/pull/273) in response to issue [#259](https://github.com/guard/listen/issues/259), in which Listen would hang when a symbolic link ('symlink') loop appeared in a project.

In addition to detecting symlink loops, the error also protect against local symlinks that point to another directory within your project, which would cause the same 'physical' directory to be watched twice by Listen. While this more common case would not cause Listen to hang, it is still discouraged because watching the same physical directory twice not only causes confusion, but also causes performance issues on some platforms in the current implementation. This error can not be disabled or suppressed through a config option for this reason (see [#339](https://github.com/guard/listen/issues/339)).

## How to correctly prevent the error in your project

You can resolve this issue by configuring Listen to not watch the directory containing the symlink loop or project-local symlink, by removing the symlink from your project's watched directories, or by modifying the symlink to point to a target outside your project's watched directories.

If you are using Listen through some other application (like Guard, Compass, Jekyll, Vagrant), check the documentation on selecting watched directories (e.g. Guard has a `-w` option, Compass allows you to specify multiple input/output directories, rerun has `-d`, etc.). File an issue in those projects if
necessary.

Unfortunately, this 'correct' solution is often constrained by several limitations of Listen's current implementation (which is itself limited by the native filesystem adapters - see [#342](https://github.com/guard/listen/issues/342) for OSX issues):

1. Listen automatically recursively watches directories ([#111](https://github.com/guard/listen/issues/111))
2. Listen automatically follows ('dereferences') symbolic links ([#25](https://github.com/guard/listen/issues/25))
3. Listen's [`ignore`](https://github.com/guard/listen#ignore--ignore) option does not *really* ignore directories for the purposes of this error- all directories are still watched by the native adapter, and events are only filtered *after* they are fired ([#274](https://github.com/guard/listen/issues/274))

For these reasons, the correct solution may be difficult to implement, for example if the error is triggered by a deeply-nested symlink in a watched directory that can't be changed.

## Case of a Guardfile
The directories method will allow you to only watch interesting folders, consider it a good practice.
```ruby
guard :rspec, rspec_options do
  # Avoid watching node_modules !
  # It was causing some errors links to listen
  directories %w(app config lib spec)
  ...
```

## Other ways to workaround the error

If you're sure that your project's structure is not causing problems and you just want the error to go away, these workarounds might help:

### Downgrade 

Since the error was added in `2.8`, you can avoid it by downgrading Listen to the latest `2.7` patch version. Add this version constraint to your `Gemfile`:
```ruby
gem 'listen', '~> 2.7.12' # prevent 2.8 and greater from being used
```

If a new Listen version fixes a severe issue which 2.7 doesn't have, please open an issue mentioning "backport to 2.7".

### Monkey-patch

If you don't care about the confusion or performance implications caused by watching a locally-symlinked directory multiple times, this unsupported monkey-patch may help silence the error:

```ruby
# Listen >=2.8 patch to silence duplicate directory errors. USE AT YOUR OWN RISK
require 'listen/record/symlink_detector'
module Listen
  class Record
    class SymlinkDetector
      def _fail(_, _)
        fail Error, "Don't watch locally-symlinked directory twice"
      end
    end
  end
end
```

### Other workarounds

Here are other tricks you could consider:

- move directories you're not interested in outside your watched directory and update the symlinks
- split your project into smaller components/gems and watch each project separately
- run multiple instances of the application using Listen
- physically make a copy of folders and rsync/synchronize their directories
- create a directory with symlinks to other directories and just watch that directory instead
- create a directory with symlinks to files you want to edit, and watch the physical directory
- on Linux, use mount bind instead of symlinks

## How to Help

- Open issues for feature requests to help improve this issue.
- Help make the documentation better (and shorter). Seriously.
- If you're a software developer, browse the open issues and feel free to ask questions
or submit pull requests. These open issues are particularly relevant to this error:
  - [#342](https://github.com/guard/listen/issues/342) OSX optimizations
  - [#279](https://github.com/guard/listen/issues/279) Reverse symlink lookup