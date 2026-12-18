# HSD 0.8.6

[Русский](README.md) · [What changed](#changes) · [Protocols](#connections) · [Setup](#setup)

HSD brings Android phone apps to the car’s built-in display. Use your usual navigator and music player, control them from the head unit, or keep them side by side in DriveDeck. Apps and their data stay on your phone.

**Warning.** One user reported a sudden increase to maximum volume during an incoming call. The affected version is unknown. Head unit volume has not been verified for 0.8.6. Do not try to reproduce the volume spike. If it occurs, stop using HSD as soon as it is safe to do so. Audio interruptions and video delays are possible. Vehicle testing of this pair is incomplete.

**Android 11 or later** · [Download HSD 0.8.6 (298)](https://github.com/SadykovIV/HSD/releases/download/v0.8.6/HSD-0.8.6.apk) · [Download DriveDeck-HSD 0.7.8 (413)](https://github.com/SadykovIV/HSD/releases/download/v0.8.6/DriveDeck-HSD-0.7.8-code413.apk)

**Android Auto (AA) requires valid AA certificates accepted by the head unit.** Install the ZIP issued to you under **Settings → Certificates → Install from ZIP**. Select the installed profile in Android Auto mode and tap **Save**.

**Choose your desktop.** DriveDeck has a dock for favourite apps and a two-window layout so you can keep your map next to your player. Android Desktop provides a separate display for phone apps. Samsung DeX is available on compatible Samsung phones. The CarBridge profile requires a compatible dashboard app installed separately.

<a id="changes"></a>

## What changed in 0.8.6

- **DriveDeck.** Updated the return to split screen, widget selection and settings sliders. The microphone indicator and clock now have separate space in the dock.
- **Android Auto.** Music packets can be sent between parts of a large USB video frame. Changes also cover cable reconnection, audio focus and a separate guidance channel for compatible head units.
- **Navigation.** HSD can read manoeuvres from other navigation apps through notification access. If a route is missing, select the app under additional navigators.
- **CarLife and CarPlay.** Updated player selection after returning from the factory radio in CarLife. CarPlay can retry display mode negotiation and resume audio after a pause.
- **Setup and logs.** Reopen the setup wizard from the maintenance section in Settings. Combined HSD and DriveDeck logs can span midnight.

[Full release notes and limitations](CHANGELOG.md#v086-en)

<a id="gallery"></a>

## The car screen and the phone

The first images are 1280 × 720 video frames decoded by a software head unit over wireless CarLife. The phone screenshots below show HSD on Android 14. The screenshots show HSD 0.8.4 and DriveDeck 0.7.4. Select an image to see it at full size.

| Two phone apps side by side | DriveDeck app drawer |
| --- | --- |
| [![Two phone apps side by side](docs/images/0.8.4/drivedeck-0.7.4-en-split.png)](docs/images/0.8.4/drivedeck-0.7.4-en-split.png) | [![DriveDeck app drawer](docs/images/0.8.4/drivedeck-0.7.4-en-apps.png)](docs/images/0.8.4/drivedeck-0.7.4-en-apps.png) |

<details>
<summary>View the built-in DriveDeck phone</summary>

| DriveDeck’s built-in phone |
| --- |
| [![DriveDeck’s built-in phone](docs/images/0.8.4/drivedeck-0.7.4-en-phone.png)](docs/images/0.8.4/drivedeck-0.7.4-en-phone.png) |

</details>

| Connected to the head unit | Choosing a connection | Settings overview |
| --- | --- | --- |
| [![Connected to the head unit](docs/images/0.8.4/hsd-0.8.4-en-home.png)](docs/images/0.8.4/hsd-0.8.4-en-home.png) | [![Choosing a connection](docs/images/0.8.4/hsd-0.8.4-en-connections.png)](docs/images/0.8.4/hsd-0.8.4-en-connections.png) | [![Settings overview](docs/images/0.8.4/hsd-0.8.4-en-settings.png)](docs/images/0.8.4/hsd-0.8.4-en-settings.png) |

<details>
<summary>View picture and audio settings</summary>

| Picture settings | Music and hands-free calls |
| --- | --- |
| [![Picture settings](docs/images/0.8.4/hsd-0.8.4-en-picture.png)](docs/images/0.8.4/hsd-0.8.4-en-picture.png) | [![Music and hands-free calls](docs/images/0.8.4/hsd-0.8.4-en-audio.png)](docs/images/0.8.4/hsd-0.8.4-en-audio.png) |

</details>

<a id="connections"></a>

## Head unit compatibility

| Head unit mode | How to connect | What to know |
| --- | --- | --- |
| Android Auto (AA) | USB, Bluetooth + Wi-Fi, or LAN | Requires a valid AA certificate. The phone or the head unit can act as the LAN server. |
| Baidu CarLife | USB or Wi-Fi | Choose the wired or wireless CarLife mode offered by your head unit. |
| Apple CarPlay | Bluetooth + Wi-Fi or USB | Wired mode is experimental. It requires the correct USB role, iAP2 and USB NCM networking on the head unit. |
| WeLink (Mapbar A1) | USB | Requires a compatible WeLink receiver. |
| CarbitLink / EasyConnection | USB or Wi-Fi | Experimental. Join the head unit’s Wi-Fi or use the phone’s hotspot. Music uses the car’s Bluetooth connection. |
| Car-Link (CarAuto Global) | USB or Wi-Fi | Experimental mode for head units that offer CarAuto Global. |
| Huawei HiCar | Bluetooth + Wi-Fi or USB (NCM) | Experimental. Wired use requires a head unit that supports USB NCM. |
| ICCOA Carlink | USB, car hotspot or Wi-Fi Direct | Experimental. Wired video and touch, and wireless discovery and pairing, were verified on the bench. Wireless projection on a factory head unit still needs confirmation. |

<a id="setup"></a>

## First connection

1. Install HSD and DriveDeck-HSD from this release on the phone.
2. Open HSD, choose a desktop and follow the wizard. It requests permissions in order and shows the available activation methods.
3. Under **Connection type**, select a mode offered by your head unit. For Android Auto, install and select a valid AA certificate.
4. Open the matching mode on the head unit. Use its projection USB port for wired connections, or follow the selected mode’s wireless setup. Tap **Connect**. If Android asks which app should open the USB device, select **HSD**.

**Updating an existing install.** Install both official APKs over the installed apps. Packages signed with the same key retain their settings. If Android reports a signature conflict, save any data you need before removing the old install. Run activation again after the update if HSD prompts you.

On Android 11–12, touch control while the phone is locked depends on its firmware and the app. The **Phone screen → Dim screen** option is available. Players that need Android’s permission to share audio can use **Settings → Audio → Share app audio** for the current session.

## Community and credits

Thanks to YegorkaPomidorka for the Baidu CarLife implementation, RotkivKiv for DriveDeck, and the Android Auto and CarPlay contributors.

[4PDA discussion](https://4pda.to/forum/index.php?showtopic=1129468) · [Telegram community](https://t.me/+H2QUrHMGm-g3ODhi) · [Support the project](https://pay.cloudtips.ru/p/41f6ecdd)
