# Why Hyperscan?

- 3-clause BSD license suits for the kernel,
- Designed to be as fast as possible,
- Tested on similar use cases with Suricata,
- Features: multi-pattern, logical combination, prefilter,
- Wire format for compiled patterns,
- Self-contained C runtime for scanning,
- No memory allocations on the datapath
- Test


# Architecture

The `linux-rex` module relies on the Hyperscan database serialization feature.
Hyperscan is designed to be modular. The `libhs_runtime.a` provides
the regular expressions engine that loads a compiled expression and
performs the scanning.

The `libhs.a` module provides configuration facilities by compiling
textual representation of a regular expression into the database format
the runtime can use.

## Limitations

The module doesn't support batch operations, as XDP doesn't provide that feature.

# Installation

See the [installation guide](Installation).

# Usage example
Refer to [usage page](https://github.com/G-Core/linux-regex-module/wiki/Using-the-linux-rex-module).

# Videos

[Netdev 0x16, THE Technical Conference on Linux Networking](https://netdevconf.info/0x16/session.html?When-regular-expressions-meet-XDP#)