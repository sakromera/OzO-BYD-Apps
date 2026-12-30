# OzO Bridge

Makes Spotify and the driver's display work with [Kinex](https://kinex.lexwah.com) on DiLink 5. It doesn't change Kinex or Spotify. [Download and install](../README.md#install)

You need Kinex and the Spotify app in the car. OzO Bridge was tested with Kinex 0.5.10 and 0.5.12.

## What it fixes

- **Spotify opens from Kinex.** Kinex looks for a different app, and OzO Bridge opens Spotify instead.
- **Kinex shows on the driver's display** again after every start.
- **The song stays on Kinex's media card,** and the steering wheel's buttons work, although the car closes Spotify whenever you switch it off.
- **BYD's own player stays quiet** while Spotify is paused.

## Set it up

1. Open **OzO Bridge** once. It should say **OzO Bridge is running**. Its screen is light or dark like the car, or as you choose below the bookmarks.
2. In Kinex, tap **⌄** on the media card and choose **OzO Bridge**, not **Spotify**.

After the car was off, the card shows your last song, paused. Tap play to go on.

## Podcast bookmarks

Tap **Save Current Moment** to remember where you are in a podcast. Later, start the same episode and tap **Jump** to go back there.

## If something doesn't work

- **"OzO Bridge could not start":** check that Wireless ADB is on and tap **Start again**. If the car asks, tick **Always allow**.
- **It won't install:** another app that uses the same internal name is in the way. Uninstall that one first. The name is `com.vivid.music.byd`, and Kinex only works with that.
- **Kinex isn't on the driver's display:** tap the gauge icon on Kinex's map. With [OzO Sight](ozo-sight.md) installed, you can also press the steering wheel's **Menu** button until Kinex comes round.
- **Another app covers the driver's display:** turn off that app's option to show something there.
