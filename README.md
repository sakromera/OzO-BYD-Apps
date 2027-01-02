# OzO apps for BYD

Free apps for the screen of BYD cars with DiLink 5.

| App | What it does | Newest version |
|---|---|---|
| **[OzO Assist](docs/ozo-assist.md)** | A voice assistant in English and Arabic for the climate, windows, navigation, Spotify, calls, reminders and your garage door. You can also reach the car from your phone. | [Download](https://github.com/sakromera/OzO-BYD-Apps/releases/latest/download/OzOAssist.apk) (31 MB) |
| **[OzO Sight](docs/ozo-sight.md)** | Shows the side camera on the main screen and behind the steering wheel while you signal. | [Download](https://github.com/sakromera/OzO-BYD-Apps/releases/latest/download/OzOSight.apk) |
| **[OzO Cluster](docs/ozo-cluster.md)** | Brings [Kinex](https://kinex.lexwah.com) back on the driver's display whenever the car starts. | [Download](https://github.com/sakromera/OzO-BYD-Apps/releases/latest/download/OzOCluster.apk) |
| **[OzO Bridge](docs/ozo-bridge.md)** | Does the same, and helps with Spotify in an older Kinex. [Which one do I need?](docs/ozo-cluster.md#ozo-cluster-or-ozo-bridge) | [Download](https://github.com/sakromera/OzO-BYD-Apps/releases/latest/download/OzOBridge.apk) |

Each app works without the others. **[All versions](https://github.com/sakromera/OzO-BYD-Apps/releases)** stay available, with what changed in each.

## Before you start

- **Your car needs DiLink 5.0,** which is based on Android 12. The apps were made for one car and tested on it, so some things may not work in yours.
- **Wireless ADB must be on in the car.** Through it, the apps reach the car's functions and install their updates. If you use Kinex, it's on already.
- **Wireless ADB is powerful.** Anyone you allow to use it can control the car's screen, so only allow apps and computers you trust.

## Install

1. Download the apps you want on a computer and copy them to a USB stick.
2. Plug it into the car, open the car's file manager and tap each file to install it.
3. Open the app. For OzO Assist, also go to **Settings → Car & System** and tap **Set up the link**.
4. The car asks whether to allow debugging. Tick **Always allow** and tap **Allow**. Each app asks once. If the car wasn't used for more than a week, it may ask again.
5. BYD stops new apps from starting with the car. If the app warns you about that, tap **Open BYD Self-start**, find the app and switch it **off**, because green means blocked there. Then go back.

## Update

Each app looks for a new version when you open its settings, and has a **Check for updates** button:

| App | Where to find it |
|---|---|
| OzO Assist | **Settings → Car & System** |
| OzO Sight | **Rules, Safety & System**, at the bottom |
| OzO Cluster | On its screen |
| OzO Bridge | At the bottom of its screen |

When there is one, tap **Update** in Park. The app downloads it, closes and opens again as the new version. Your settings stay.

**By hand:** download the new file and install it over the old one, as described under [Install](#install). Don't uninstall the old one first, or you lose your settings.

## Remove

1. **Give BYD its own apps back.** If you turned off BYD's voice assistant or Media Center in OzO Assist, turn them on again there first. They are **Wheel button opens only OzO** under **Voice & AI**, and **Turn off BYD's Media Center** under **Car & System**.
2. **Uninstall the apps** like any other, then restart the car's screen.
3. **Delete what stays behind.** In the car's file manager, delete the folders **OzOAssist**, **OzOSight** and **Pictures/OzOAssist**, if they are there. The last one holds pictures from the car's cameras that you took by voice.
4. **Let the car dim its screens again.** Only if you have used **Brightness** under **Screens**: set BYD's own sliders for the main screen and the instrument cluster once in bright daylight and once in the dark.

OzO Cluster and OzO Bridge also turn off BYD's own map on the driver's display, because it covers Kinex. To get it back, connect a computer to the car over ADB and run `adb shell pm enable com.byd.launchermap`.

## Get help

[Open an issue](https://github.com/sakromera/OzO-BYD-Apps/issues) and tell us:

- your car's model and its software version
- the app and its version, which is shown next to **Check for updates**
- what you did, what you expected and what happened

You need a free GitHub account to post. **Everything you post is public**, so leave out keys, passwords, addresses and anything else that shows where you live.

## Safety

These apps can open windows, the sunroof, the trunk and a garage door. Look before you tap, and set things up while parked. The cameras add to your mirrors and your own eyes, and don't replace them. You use the apps at your own risk.

They are not made or approved by BYD, Spotify, Google, eWeLink or the makers of Kinex.

## Privacy

The apps have no ads and no tracking. Some functions use online services, such as Google Gemini for voice. The [privacy policy](PRIVACY.md) lists what each of them gets.

## Thanks to

- [Open Charge Map](https://openchargemap.org) contributors for the charging stations in Egypt ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/))
- [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors for places, and [Photon](https://photon.komoot.io) for searching them
- [Open-Meteo](https://open-meteo.com) for the weather ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/))
- [Hotspot Keeper](https://github.com/ramparc/Hotspot-Keeper) by ramparc for the idea of holding on to a phone's hotspot
- [Kotlin](https://kotlinlang.org), [Jetpack Compose](https://developer.android.com/compose), [OkHttp](https://github.com/square/okhttp), [MediaPipe](https://github.com/google-ai-edge/mediapipe) and [ZXing](https://github.com/zxing/zxing), used in OzO Assist under the [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0)
