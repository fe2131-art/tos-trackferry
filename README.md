# trackferry for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for trackferry 1.22.0,
packaged unmodified from the official upstream Docker image.
Official site: https://github.com/madrays/trackferry
Help / documentation: https://github.com/madrays/trackferry
Source repository: https://github.com/fe2131-art/tos-trackferry
Publisher: fe2131-art

## Package contents

The submitted package (`trackferry-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `trackferry-fe2131art.lang`, `trackferry-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-trackferry#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the MIT licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-trackferry (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: no telemetry or analytics. For songs missing from your library, search, charts, lyrics, covers and hot comments, TrackFerry can contact Kuwo, Kugou, Migu and NetEase Cloud Music (and QQ Music charts) with the song title and artist; cover and lyric filling is on by default and can be switched off. Optional connections you configure can contact Xiaomi for speaker control, Feiniu Music, Navidrome, Jellyfin, Emby or a Subsonic server you add, NetEase with your session if you log in, Home Assistant, webhook or bot endpoints you enter, and AI or speech services you enter; none are configured by default. Music alarms can fetch public-holiday data from jsDelivr or GitHub. The daily update check is off in this package; a manual check in Settings still contacts GitHub. There is no default account or open registration: read the one-time setup code from data/private/setup_code in the app data folder and set the admin password immediately. Keep http://<NAS>:18962/ on a trusted LAN only and never forward it. Android TV pairing and DLNA/Chromecast casting are off in this package because upstream needs host networking for them. Only play, cache or copy music you have the right to use.

## Licence

Upstream licence: MIT
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: no telemetry or analytics. For songs missing from your library, search, charts, lyrics, covers and hot comments, TrackFerry can contact Kuwo, Kugou, Migu and NetEase Cloud Music (and QQ Music charts) with the song title and artist; cover and lyric filling is on by default and can be switched off. Optional connections you configure can contact Xiaomi for speaker control, Feiniu Music, Navidrome, Jellyfin, Emby or a Subsonic server you add, NetEase with your session if you log in, Home Assistant, webhook or bot endpoints you enter, and AI or speech services you enter; none are configured by default. Music alarms can fetch public-holiday data from jsDelivr or GitHub. The daily update check is off in this package; a manual check in Settings still contacts GitHub. There is no default account or open registration: read the one-time setup code from data/private/setup_code in the app data folder and set the admin password immediately. Keep http://<NAS>:18962/ on a trusted LAN only and never forward it. Android TV pairing and DLNA/Chromecast casting are off in this package because upstream needs host networking for them. Only play, cache or copy music you have the right to use.
