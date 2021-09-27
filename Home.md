# Apple System Logger

The apple-system-logger (asl) library is a Ruby interface for the Mac equivalent of syslog. It has been available since Darwin 10.4.

# Requirements
* This library will only work on a Mac (hopefully that was obvious).
* ffi
* rspec (development only)
* rake (development only)

# Synopsis
```ruby
require 'apple-system-logger'

# With defaults
log = Apple::System::Logger.new
log.warn("This is a warning")

# With all possible options, including multicast to $stderr
log = Apple::System::Logger.new(
  facility: 'com.apple.console',
  level: Apple::System::Logger::ASL_LEVEL_WARNING,
  progname: 'myprog',
  logdev: $stderr
)

log.warn("This is also a warning")

# Search for logs
log = Apple::System::Logger.new
results = log.search(:sender => 'bootlog', :level => 5)

# Always do this when finished, or use the block version of the constructor
log.close
```
