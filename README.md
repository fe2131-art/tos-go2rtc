# go2rtc for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for go2rtc 1.10.0,
packaged unmodified from the official upstream Docker image.
Official site: https://github.com/AlexxIT/go2rtc
Help / documentation: https://github.com/AlexxIT/go2rtc
Source repository: https://github.com/fe2131-art/tos-go2rtc
Publisher: fe2131-art

## Package contents

The submitted package (`go2rtc-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `go2rtc-fe2131art.lang`, `go2rtc-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-go2rtc#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the MIT licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-go2rtc (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: with the seeded configuration the server makes no outbound calls (WebRTC STUN servers disabled, no camera configured); only the camera and service endpoints you configure (for example your RTSP/ONVIF cameras, or Ring, Nest, Wyze, Tapo, Xiaomi, Tuya, ngrok, pinggy or WebTorrent if you enable them) are contacted, sending stream requests, the NAS source IP and the credentials you configured. Only port 18554 is published, so WebRTC/HomeKit playback does not work in this package. Plain HTTP, trusted LAN only. No other third-party API calls, analytics or telemetry. Root-start exemption: the start wrapper must run as root to seed go2rtc.yaml with a random admin password and chown the TOS data folder to the nobody user (uid/gid 65534), then drops privileges with setpriv; go2rtc itself runs as the unprivileged nobody user

## Licence

Upstream licence: MIT
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: with the seeded configuration the server makes no outbound calls (WebRTC STUN servers disabled, no camera configured); only the camera and service endpoints you configure (for example your RTSP/ONVIF cameras, or Ring, Nest, Wyze, Tapo, Xiaomi, Tuya, ngrok, pinggy or WebTorrent if you enable them) are contacted, sending stream requests, the NAS source IP and the credentials you configured. Only port 18554 is published, so WebRTC/HomeKit playback does not work in this package. Plain HTTP, trusted LAN only. No other third-party API calls, analytics or telemetry.
