# OzO Cluster

Brings [Kinex](https://kinex.lexwah.com) back on the driver's display whenever the car starts. That's all it does. [Download and install](../README.md#install)

You need Kinex in the car, with Wireless ADB on. OzO Cluster doesn't change Kinex, never opens anything on the main screen and doesn't touch your music.

**This first version is new and hasn't been tried in a car yet.** Set it up while parked. If it doesn't work in yours, [OzO Bridge](ozo-bridge.md) does the same.

## OzO Cluster or OzO Bridge?

| | OzO Cluster | [OzO Bridge](ozo-bridge.md) |
|---|---|---|
| Kinex on the driver's display after every start | Yes | Yes |
| Helps with Spotify in Kinex, and has podcast bookmarks | No | Yes |

With Kinex 0.6.0, Spotify opened from Kinex without our help and its last song stayed on the card, so try OzO Cluster first. If Spotify doesn't open from your Kinex, use OzO Bridge. You don't need both.

**Moving from OzO Bridge?** Its podcast bookmarks are deleted with it. [Set up](#set-it-up) OzO Cluster first, then uninstall OzO Bridge. On Kinex's media card, tap **⌄** and choose **Spotify**.

## Set it up

1. Open **OzO Cluster** and tap **Show Kinex**. If the car asks whether to allow debugging, tick **Always allow** and tap **Allow**.
2. If it warns that BYD stops it from starting with the car, tap **Open BYD Self-start** and switch **OzO Cluster** off there. Green means blocked.
3. Kinex appears on the driver's display, and OzO Cluster says **Working**.

From then on, Kinex comes back by itself, usually within a minute after the car starts. It does that once per start, so what you choose for that display later stays. Opening or updating OzO Cluster doesn't change the display.

## If something doesn't work

- **Kinex isn't on the driver's display:** open OzO Cluster and tap **Show Kinex**.
- **"Not running":** check that Wireless ADB is on, then tap **Show Kinex**.
- **Kinex comes back although you pressed Menu:** that can happen in the first half minute after it appears, while the car is still starting. Press **Menu** again.
- **It only works by hand, not after a start:** BYD blocks it from starting with the car. See step 2.
- **Another app covers the driver's display:** turn off that app's option to show something there. OzO Cluster already turns off BYD's own map there, and [Remove](../README.md#remove) says how to get it back.
