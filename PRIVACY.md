# Privacy policy for the OzO apps

**In effect since:** December 28, 2026
**Covers:** OzO Assist, OzO Sight and OzO Bridge

The apps have no ads, no tracking and no user accounts, and their developer gets no reports about you or your car. The one exception is OzO's relay for the [phone remote](#the-phone-remote), which is off until you turn the remote on.

Your settings, trips and reminders are stored only in the car. Keys and passwords that you enter are stored there encrypted.

## What leaves the car

**All three apps**

| Service | When | What it gets |
|---|---|---|
| GitHub | When you open an app's settings, usually at most every 6 hours, and when you check for or install an update | A request for the list of versions or the app file |

**OzO Assist**

| Service | When | What it gets |
|---|---|---|
| The car's speech recognition, often Google's | When you give a command without Gemini | Your voice, if it can't work offline |
| Google Gemini | While you talk to OzO, if you added a Gemini key | Your voice and what you ask. Also the time, the car's gear, speed, battery, temperatures and tire pressures, the names of your favourite contacts and smart devices, a short summary of the conversation so far, and the answers OzO finds for you, such as places near you |
| Photon and OpenStreetMap's Nominatim | When you search for an address or place by name | What you search for, and where the car is |
| Overpass, a server for OpenStreetMap | When you ask for something nearby, such as a pharmacy | What you look for, and where the car is |
| Open-Meteo | When you ask for the weather | The place you ask about, or where the car is |
| eWeLink | If you sign in to it | Your sign-in, and the commands for your devices |
| Home Assistant | If you set it up | Commands, sent to your own server |
| Google's connection test | While OzO keeps the car on your phone's hotspot | An empty request every now and then, so that the phone doesn't switch the hotspot off |
| Hugging Face | If you download an offline model | A request for the file |
| Cloudflare | If you use the phone remote from anywhere | See [below](#the-phone-remote) |

**OzO Bridge**

| Service | When | What it gets |
|---|---|---|
| Spotify's picture server | When a song's cover is missing | A request for that cover |

**OzO Sight** sends nothing else, and it doesn't record anything. OzO Assist can take a picture with the car's cameras through it, but only when you ask. By voice, the picture is saved in the car. From the phone remote, it goes to your phone.

Destinations and songs go to the apps you use for them, such as Google Maps or Spotify.

Like every website, these services also see the internet address your car uses. Their own privacy policies apply. For Gemini, that's [Google's](https://ai.google.dev/gemini-api/terms): on its free plan, Google may use what you say to improve its products, and people may read it.

## The phone remote

- **On the same Wi-Fi or over Tailscale,** your phone talks to the car directly.
- **From anywhere,** everything goes through a relay at Cloudflare. A new installation uses OzO's relay, which the developer runs. You can choose **My own relay** or **Off** instead, under **Settings → Phone → Use it from anywhere**.

**What passes through a relay** while your phone is connected: the car's status and location, your recent trips and charges, your Home and Work addresses, your favourite contacts with their numbers, your Home Assistant address and device names, camera pictures you take from the phone, and everything you do or type on the phone, including keys. The connections are encrypted, but the relay itself could read it. The developer doesn't look at it and uses it only to pass it on.

**What a relay keeps:** the car's last status and where it was parked, so that your phone can show it while the car sleeps. Also a climate start that you scheduled, and a fingerprint of your phones' sign-in to recognize them.

**To keep it to yourself,** use your own relay, or enter keys and contacts in the car instead of on the phone.

Choosing **Off** or another relay asks the old relay to delete what it kept, and so does **Sign out all phones**. Turning off **Phone remote** stops new data.

## Delete everything

1. If you used the phone remote from anywhere, choose **Off** under **Settings → Phone → Use it from anywhere** while the car is online. OzO then asks the relay to delete what it kept. If it says that the cleanup is pending, wait before you go on.
2. [Remove the apps](README.md#remove), including the folders they leave behind.

## Changes and questions

A new version of this policy appears on this page, with a new date. If you have a question, [open an issue](https://github.com/sakromera/OzO-BYD-Apps/issues). Issues are public, so don't post anything private there.
