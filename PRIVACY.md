# Privacy policy for the OzO apps

**In effect since:** January 2, 2027
**Covers:** OzO Assist, OzO Sight, OzO Cluster and OzO Bridge

The apps have no ads, no tracking and no user accounts, and their developer gets no reports about you or your car. The one exception is OzO's relay for the [phone remote](#the-phone-remote), which is off until you turn the remote on.

Your settings, trips and reminders are stored only in the car, and the keys and passwords that you enter are encrypted there. If you use the phone remote, [your phone keeps some of it](#the-phone-remote), too.

## What leaves the car

**All apps**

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

**OzO Cluster** sends nothing else.

**OzO Sight** sends nothing else, and it doesn't record anything. OzO Assist can take a picture with the car's cameras through it, but only when you ask. By voice, the picture is saved in the car. From the phone remote, it goes to your phone.

Destinations and songs go to the apps you use for them, such as Google Maps or Spotify.

Like every website, these services also see the internet address your car uses. Their own privacy policies apply. For Gemini, that's [Google's](https://ai.google.dev/gemini-api/terms): on its free plan, Google may use what you say to improve its products, and people may read it.

## The phone remote

- **On the same Wi-Fi or over Tailscale,** your phone talks to the car directly.
- **From anywhere,** what you see and do goes through a relay at Cloudflare. That's the car's status and location, trips, addresses, contacts, pictures and your commands. A new installation uses OzO's relay, which the developer runs. You can choose **My own relay** or **Off** instead, under **Settings → Phone → Use it from anywhere**.

**What a relay can read** depends on your version of OzO Assist:

- **From 1.3.0 on: nothing of the above, and it can't give commands.** Car and phone encrypt everything with a key that only they know, from the code on the car's screen. The relay still sees their internet addresses, when they are connected, how much they send, the time of a climate start that you schedule, and when it passes on a notification.
- **Up to 1.2.0,** the connections are encrypted, but the relay itself could read what passes through: the car's status and location, your recent trips and charges, your Home and Work addresses, your favourite contacts with their numbers, your Home Assistant address and device names, camera pictures you take from the phone, and everything you do or type on the phone, including keys. The developer doesn't look at it. Update the app, then scan the new code with each phone.

The page that you see on your phone comes from the relay too. Someone who took over the relay could change that page. With your own relay, only you can.

**What a relay keeps:** the car's last status and where it was parked, so that your phone can show it while the car sleeps. Also a climate start that you scheduled, a place that you sent to the sleeping car, how often your car and phones used the relay that day, and a fingerprint of their sign-in to recognize them. From 1.3.0 on, all but the last two are encrypted there too.

**Notifications** are off until you turn them on in the page on your phone. The relay then also keeps the address that your phone's browser gives it for them, and while the car is parked, the note that you get when you leave. A notification reaches your phone through the company behind its browser: Apple, Google, Microsoft or Mozilla. They see that your phone gets one, and when, but they can't read it, and neither can the relay. The car encrypts it for your phone.

**When it deletes this:** as soon as you choose **Off** or another relay, or tap **Sign out all phones**, while the car is online. Otherwise once the car hasn't connected for 30 days. A place goes earlier: a day after the car got it, or after 7 days if it didn't. A phone's address goes when you turn off its notifications or tap **Sign out this phone** on it. Turning off **Phone remote** stops new data.

**What your phone keeps:** what the car told it last, so that the page shows it at once, even without signal. That's the car's status, where it was parked, your latest trips and charges, your shortcuts, and the names of your smart devices. The phone deletes this when you tap **Sign out this phone** on it. On an iPhone, also remove OzO from the home screen then, because its icon holds the key to your car. After **Sign out all phones** in the car, each phone deletes it the next time it opens the page with signal.

## Delete everything

1. If you used the phone remote from anywhere, choose **Off** under **Settings → Phone → Use it from anywhere** while the car is online. OzO then asks the relay to delete what it kept. If it says that the cleanup is pending, wait before you go on.
2. [Remove the apps](README.md#remove), including the folders they leave behind.

## Changes and questions

A new version of this policy appears on this page, with a new date. If you have a question, [open an issue](https://github.com/sakromera/OzO-BYD-Apps/issues). Issues are public, so don't post anything private there.
