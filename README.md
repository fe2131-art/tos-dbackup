# dbackup for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for dbackup 5.1.0-1,
packaged unmodified from the official upstream Docker image.
Official site: https://github.com/Skyfay/DBackup
Help / documentation: https://docs.dbackup.app/
Source repository: https://github.com/fe2131-art/tos-dbackup
Publisher: fe2131-art

## Package contents

The submitted package (`dbackup-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `dbackup-fe2131art.lang`, `dbackup-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-dbackup#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the GPL-3.0 licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-dbackup (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: by default this package checks api.github.com for new DBackup releases (plain GET to api.github.com/repos/Skyfay/DBackup/tags, at startup and once a day; you can turn the update check off in the settings). The check sends no data beyond the request itself; api.github.com is the GitHub API, hosted in the US. The package sends no telemetry and no backup data. The backup sources, destinations and notification channels are only the ones you configure yourself: the local /backups volume works on its own, and S3, FTP, SFTP, WebDAV, SMB, Dropbox, Google Drive and other storage destinations, database servers, SSH hosts and notification services (Discord, Slack, Telegram, email, webhooks and others) are contacted only after you set them up with your own credentials; their destination and region depend on the provider you choose. First visit creates the administrator account; there is no default password and later browser sign-ups are refused. The web UI uses HTTPS with a self-signed certificate by default (plain HTTP if HTTPS is disabled), so keep port 19565 on a trusted LAN only and never expose it directly to the internet. This package is not affiliated with or endorsed by the DBackup project. If the app data folder is not writable, the app runs from a live folder under /tmp for that run and imports readable data; live-folder data survives restarts but not reinstalls, and an unreadable old encryption key is regenerated instead of reused (backups sealed with the old key stay unrestorable).

## Licence

Upstream licence: GPL-3.0
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: by default this package checks api.github.com for new DBackup releases (plain GET to api.github.com/repos/Skyfay/DBackup/tags, at startup and once a day; you can turn the update check off in the settings). The check sends no data beyond the request itself; api.github.com is the GitHub API, hosted in the US. The package sends no telemetry and no backup data. The backup sources, destinations and notification channels are only the ones you configure yourself: the local /backups volume works on its own, and S3, FTP, SFTP, WebDAV, SMB, Dropbox, Google Drive and other storage destinations, database servers, SSH hosts and notification services (Discord, Slack, Telegram, email, webhooks and others) are contacted only after you set them up with your own credentials; their destination and region depend on the provider you choose. First visit creates the administrator account; there is no default password and later browser sign-ups are refused. The web UI uses HTTPS with a self-signed certificate by default (plain HTTP if HTTPS is disabled), so keep port 19565 on a trusted LAN only and never expose it directly to the internet. This package is not affiliated with or endorsed by the DBackup project. If the app data folder is not writable, the app runs from a live folder under /tmp for that run and imports readable data; live-folder data survives restarts but not reinstalls, and an unreadable old encryption key is regenerated instead of reused (backups sealed with the old key stay unrestorable).
