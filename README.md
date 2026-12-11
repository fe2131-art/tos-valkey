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

## Package contents

The submitted package (attached to this repository's Releases) contains exactly four files at the root: `config.ini`, the `.lang` listing text, the `.svg` icon and `docker-compose.yml`, per Chapter 9 of the TOS 7 Application Development Guide. This repository holds the package sources (`src/`), the build script (`build_packages.py`) and the upstream licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network. Privacy policy URL: https://github.com/fe2131-art/tos-valkey#privacy-policy

## Third-party API disclosure

Third-party API disclosure: this packaging adds no third-party API calls, analytics or telemetry of its own. Any external connections are made by the upstream application itself as part of its own features (such as integrations, notifications or update checks that the user configures or enables), sending only the data needed for those features to the destinations involved; see the upstream documentation linked above for details.
