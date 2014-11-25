### If you're in a hurry ...

Try Polling mode first (see `:force_polling` option), because it works very differently than the default, optimized modes. If Polling is too slow, make sure you're watching only relevant directories and using ignore rules to speed things up (works only in Polling).

### If Polling mode still doesn't help you ...

1) if you aren't getting any events, try on a new non-Dropbox, folder try copying files into that folder to trigger events, check our ignore rules, try saving files from different editors (really!), try without symlinks, etc. (see TROUBLESHOOTING below for more ideas)

2) if you're getting too many events, try increasing the `:wait_for_delay` option to "pack" events together in less frequent batches

3) if the events aren't consistent, try better ignore rules, play with the `:wait_for_delay` and `:latency` options

4) if an upgrade broke, checkout the release notes (which are often very, very short): https://github.com/guard/listen/releases

5) check through the current open issues - there shouldn't be too many, next, search through closed issues to get a sense of what could be wrong or what to report

You can also checkout various versions of listen to compare, e.g. in your Gemfile:

```ruby
gem 'listen', '~> 2.7.12' # sticks to 2.7 versions, avoids 2.8 and later
```

or more specifically:

```ruby
gem 'listen', '~> 2.7.11'
```

### Debugging the issue yourself first ...

Set the environment variable `LISTEN_GEM_DEBUGGING` to "1" or "2", e.g.
```bash
$ LISTEN_GEM_DEBUGGING=1 listen -v
```

or

```bash
$ export LISTEN_GEM_DEBUGGING=1
$ listen -v
```

or on Windows:

```bash
C:> set LISTEN_GEM_DEBUGGING=1
C:> listen -v
```

### If that doesn't say what's wrong ...

Output from using  (debug mode) is often *crucial* to quickly diagnosing and fixing issues.

There are TOO MANY possible and surprising reasons why Listen "doesn't work as expected" (e.g. Dropbox folders, editor settings, system limits) - and the best way to find out is by going through these 3 steps first:

See [TROUBLESHOOTING](https://github.com/guard/listen/blob/master/TROUBLESHOOTING.md)

Once you've reproduced the problem in debug mode (`LISTEN_GEM_DEBUGGING`), paste the output it into a Gist and link it to your issue.
