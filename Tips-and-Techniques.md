# Tips and Techniques

## Setup
1. Watch *only* directories you're interested in.
2. Set your editor to save quickly (e.g. without backup files, without atomic-save)
3. Tweak the `:latency` and `:wait_for_delay` options until you get good results (see docs)
4. Add`:ignore` rules to silence all events you don't care about (reduces a lot of noise, especially if you use it on directories)

## Performance
1. If you're using Polling or MacOS, ignore rules can *really* help
2. See the performance section in Readme
3. Don't use a OSX (because it uses an expensive "half-polling" mode)
4. Disable atime on your filesystem
5. Use LISTEN_GEM_DEBUGGING to see how quickly things are happening under the hood and where the bottlenecks are