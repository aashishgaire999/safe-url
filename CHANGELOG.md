# Changelog

## 0.1.0

First npm release, as `ssrf-safe-url`.

- `checkUrl`: accepts only public `https` links. Blocks private, local, reserved and cloud metadata addresses, IPv4 written in decimal, hex or octal, IPv4 wrapped in IPv6, and local-only names.
- `isPublicAddress`: true only for public IPv4 and global unicast IPv6.
- `safeFetch` (`ssrf-safe-url/node`): checks the address at connect time, re-checks every redirect, and caps time, redirects and size.
- `publicLookup` (`ssrf-safe-url/node`): a DNS lookup for your own Node client that refuses private addresses.
