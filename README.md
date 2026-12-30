# pyload-ng for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for pyload-ng 0.5.0,
packaged unmodified from the official upstream Docker image.
Official site: https://pyload.net/
Help / documentation: https://github.com/linuxserver/docker-pyload-ng
Source repository: https://github.com/fe2131-art/tos-pyload-ng
Publisher: fe2131-art

## Package contents

The submitted package is released as `pyload-ng_x86_64.tar.gz` and
`pyload-ng_aarch64.tar.gz` (attached to this repository's Releases) and
submitted to the portal as `pyload-ng-fe2131art_0.5.0_x86_64.tar.gz`
and `pyload-ng-fe2131art_0.5.0_aarch64.tar.gz`; it contains exactly
four files at the root:
`config.ini`, `pyload-ng-fe2131art.lang`, `pyload-ng-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-pyload-ng#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the AGPL-3.0 licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-pyload-ng (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: this package sends no telemetry and performs no update check (the UpdateManager addon is disabled by default). Downloads are its core function: it connects to file hosters and direct links only when you add a download; hoster accounts are an optional premium feature and free downloads work without an account. It holds no link index and provides no indexed content itself. It runs as a non-root user (1000:1000). The admin password is generated before first start and stored in the data folder; there is no default password. Plain HTTP, trusted LAN only.

## Licence

Upstream licence: AGPL-3.0
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: this package sends no telemetry and performs no update check (the UpdateManager addon is disabled by default). Downloads are its core function: it connects to file hosters and direct links only when you add a download; hoster accounts are an optional premium feature and free downloads work without an account. It holds no link index and provides no indexed content itself. It runs as a non-root user (1000:1000). The admin password is generated before first start and stored in the data folder; there is no default password. Plain HTTP, trusted LAN only.
