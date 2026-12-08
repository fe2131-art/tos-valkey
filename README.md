# Valkey for TOS 7 (TerraMaster App Center package)

A TOS 7 **Docker application package** for
[Valkey](https://github.com/valkey-io/valkey) — a high-performance
in-memory key/value data store for caching and other realtime
workloads, compatible with Redis clients — for TerraMaster NAS
devices running TOS 7.0+.

Single container, no external database. Packaged from the
official Valkey container image, `valkey/valkey:9.2.1`. RDB
snapshots are stored in the TOS data folder.

## License

Valkey is licensed under the **BSD-3-Clause** license; see
`upstream-LICENSE.txt`. There is no commercial carve-out
in the shipped image.

## First run

There is no web interface: applications connect with a Valkey
or Redis client to port 18146 on the NAS. No password is set
by default and the protocol is unencrypted, so anyone who can
reach the port can read and change all data — use it only on a
trusted LAN and never expose it to the internet. Back up the
data folder with the rest of your NAS data: it holds the
snapshots.
