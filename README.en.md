![MagicTube for Android and Android TV, by MagicMax](docs/cover.png)

[Русский](README.md) · **English**　 |　 [Install](#install) · [Release history](CHANGELOG.md) · [FAQ](FAQ.md) · [Telegram bot](https://t.me/MagicTube_bot)

# MagicTube

[![APK downloads on GitHub](https://magictube.magicmax.dev/site/downloads.svg)](https://github.com/MagicMaxLabs/MagicTube/releases)

MagicTube is a free, independent YouTube client for videos, Shorts, live streams and music. The interface is designed for **Android TVs and TV boxes, Android car head units and smartphones**. Use a remote on your TV or touch controls on your car display or phone. Phones also support a mini player and background audio playback.

Once testing is complete, we’ll **make the entire MagicTube repository public** and release the app’s source code under the [MIT license](LICENSE).

**MagicTube 0.2.0 (b359)** · Android 8.0 or later · ARMv7, ARM64 and x86-64

<p align="center">
  <a href="docs/screenshots/tv-home.png"><img src="docs/screenshots/tv-home.png" width="74%" alt="TV home screen with focus on the first video"></a>
  <a href="docs/screenshots/phone-home.png"><img src="docs/screenshots/phone-home.png" width="23.4%" alt="Phone home screen"></a>
</p>

*Home on Android TV and a phone. Both screenshots use sample videos and artwork.*

[Download the APK from GitHub Releases](https://github.com/MagicMaxLabs/MagicTube/releases) · [Verify the file](BUILDING.md#english) · [What’s new in b359](docs/releases/b359.md#english)

## Key features

- **Music and videos.** Open **«Релизы» (Releases)** on an artist’s channel and play tracks directly from the album page. When YouTube links a song to its official video, you can switch between the two without losing your queue. Return to the catalog and playback continues in a compact mini player.
- **Resume a playlist.** MagicTube remembers which video you were watching and where you stopped. Open the playlist and select **“Продолжить” (Resume)** to pick up at the same point in that video.
- **[MagicTubeVPN](#magictubevpn).** Turn on the free built-in VPN without entering server details. Only MagicTube traffic goes through it.
- **Yandex voice-over translation.** Enable voice-over translation directly in the player for supported videos.
- **Home screen.** Put Continue watching first, choose which feeds to show, hide watched videos and remove duplicates across feeds.
- **Live chat.** Keep chat beside the video or overlay it on the shaded right side. Messages include timestamps. Scroll up to read without losing your place as new messages arrive. Select “К новым” to follow the latest messages again.
- **Playback queue.** Queue videos while you watch. Once a stream ends, MagicTube can open the next queued video or a recommendation after 15 seconds. Press Back or select “Отмена” to cancel the transition.
- **Audio settings.** Choose an audio track, even out volume changes and adjust audio timing separately for regular videos and Shorts.
- **SponsorBlock.** The player skips segments marked by the community in selected categories, including sponsorships, intros and end credits.
- **TV controls.** Hold OK on a video card for about a second to open its menu. Reorder player controls and adjust the seek interval, control timeout and screen dimming.

Sign in to your YouTube account to access subscriptions. YouTube may also require sign-in for videos and live streams. Chat, audio tracks, resolutions and seeking depend on the video and device.

## Telegram Mini App

The Telegram Mini App lets you control MagicTube on a TV from your phone. To play a video on the TV, send its YouTube link in a private chat with [@MagicTube_bot](https://t.me/MagicTube_bot). Choose **“Смотреть сейчас”** to play it now or **“В очередь”** to add it without interrupting playback.

### Pairing a TV

1. On the TV, open **Настройки → Telegram-пульт** and turn on the remote. Keep MagicTube open.
2. Scan the QR code on the TV. To enter the ID manually, [open the Telegram bot](https://t.me/MagicTube_bot), tap **“Открыть пульт MagicTube”**, choose **“Добавить TV”**, enter the ID and tap **“Запросить привязку”**.
3. Review the request on the TV and select **“Разрешить”**. If you have more than one TV, choose the one you want in the Mini App.

| Tab | Available controls |
| --- | --- |
| **Пульт · Remote** | Navigate menus, pause playback, change volume or jump to a specific point. |
| **Видео · Video** | Type on your phone and let the TV run the search. You can also paste a YouTube link or video ID. |
| **Очередь · Queue** | Review the queue and select a video to play. |
| **Сеть · Network** | Toggle MagicTubeVPN or configure your own connection. |
| **Настройки · Settings** | Choose video quality, speed, subtitles and audio, dim the screen or download an available update to the TV. |

The remote works while MagicTube is open on the TV. Revoke access from **Telegram-пульт** on the TV.

## MagicTubeVPN

**MagicTubeVPN is free.** I maintain the service myself and will do my best to keep it running reliably. If it’s down, please email me at [max@magicmax.dev](mailto:max@magicmax.dev) with your device model and the approximate time of the outage.

MagicTubeVPN routes only MagicTube traffic through the VPN and configures the connection automatically. No manual server address or system VPN configuration is required. Other apps retain their existing network settings.

- **On the device**, open **Настройки → Подключение → MagicTubeVPN**.
- **On your phone**, select the TV in the Mini App and open **Сеть → MagicTubeVPN**.

Manual profiles are hidden on both the device and the remote while MagicTubeVPN is on. Turn it off to use your own profile or connect directly. Update checks and APK downloads use a separate connection.

### Custom connections

MagicTube supports **VLESS, Hysteria 2, Trojan, Shadowsocks, TUIC, AnyTLS and WireGuard** profiles, as well as **SOCKS5, HTTP and HTTPS** proxies. To add a profile from your phone, open **Сеть → Добавить подключение** (Network → Add connection) in the Telegram remote.

You can connect directly to YouTube or turn on MagicTubeVPN on the device without Telegram.

## Install

1. Open [Releases](https://github.com/MagicMaxLabs/MagicTube/releases), select a release and download the APK under **Assets**. The same file works on phones, car head units, TVs and TV boxes.
2. [Verify the SHA-256 checksum](BUILDING.md#english), open the APK and confirm installation in Android. You can transfer it to a TV on a USB drive.

### First launch

MagicTube checks whether it can reach YouTube. If the connection fails, you can turn on the free **MagicTubeVPN** service or add your own profile using the [Telegram remote](#telegram-mini-app).

Once YouTube is available, choose **«Добавить аккаунт»** (Add account) and follow the instructions on screen. To sign in later, select **«Позже»** (Later). You can return to **Настройки → Аккаунты** (Settings → Accounts) at any time.

To change the layout, go to **Настройки → Оформление → Режим интерфейса** and choose **“ТВ”** or **“Телефон”**.

To check for updates, go to **Настройки → О приложении → Проверить обновления**.

If you choose MagicTubeVPN during initial setup and it cannot connect within 20 seconds, MagicTube automatically sends the error code and app build number to its server. The server adds the receipt time and retains these three fields for seven days. This report is separate from optional diagnostics. [Privacy details in Russian](PRIVACY.md#подключение-и-обновления).

## Screenshots

The screenshots show the Russian interface in dark mode on a TV and light mode on a phone. Select an image to open it at full resolution.

<p>
  <a href="docs/screenshots/tv-player.png"><img src="docs/screenshots/tv-player.png" width="49%" alt="TV player settings"></a>
  <a href="docs/screenshots/tv-feeds.png"><img src="docs/screenshots/tv-feeds.png" width="49%" alt="Home feed order on TV"></a>
</p>
<p align="center">
  <a href="docs/screenshots/phone-settings.png"><img src="docs/screenshots/phone-settings.png" width="29%" alt="Phone settings"></a>
  <a href="docs/screenshots/phone-player.png"><img src="docs/screenshots/phone-player.png" width="29%" alt="Phone player options"></a>
  <a href="docs/screenshots/phone-feeds.png"><img src="docs/screenshots/phone-feeds.png" width="29%" alt="Home feed filters on mobile"></a>
</p>

## A note from the developer

It all started with a black screen as I tried to get the animated short *Big Buck Bunny* to play. By the time MagicTube reached its first public release, version 0.2.0, I was already on **build 354**.

The design is still far from perfect. I’ll keep refining the interface across all supported devices.

## Help improve MagicTube

You can help us identify and fix issues by enabling automatic diagnostic uploads. For example, these reports can help us understand why a live stream stops on a particular TV model.

Participation is optional. Recording and uploads are off by default on a fresh install. Before enabling uploads, review [what data is sent to the MagicTube server (in Russian)](PRIVACY.md#диагностика). In addition to errors, reports include the device model, Android and app versions, network metrics and the IDs of videos you open.

1. Open **Настройки → О приложении → Диагностика** (Settings → About → Diagnostics). When an update is available, **«Обновления»** (Updates) replaces **«О приложении»** (About).
2. Select **«Отправлять диагностику разработчику»** (Send diagnostics to the developer) and confirm with **«Включить»** (Enable).

Recording starts automatically. Only new records are sent to the server. Uploads continue after the app restarts. To stop both recording and uploads, turn off **«Запись диагностики»** (Record diagnostics) in the same menu.

## Help and participation

[FAQ](FAQ.md) · [Report a bug](CONTRIBUTING.md) · [Security](SECURITY.md) · [Privacy](PRIVACY.md) · [Third-party notices](THIRD_PARTY_NOTICES.md)

The MIT license applies to MagicTube’s own code. [Third-party components](THIRD_PARTY_NOTICES.md) retain their own licenses.

MagicTube is independent of Google and YouTube. Service names and content belong to their respective owners.
