# OzO Assist

A voice assistant for the car, in English and Arabic. [Download and install](../README.md#install)

## Set it up

1. **Link to the car:** go to **Settings → Car & System** and tap **Set up the link**. Without it, OzO can't reach the climate, windows and the rest of the car.
2. **Gemini key:** go to **Settings → Voice & AI → Gemini key**. OzO needs it for questions and conversations. Car commands work without it. You can get a free key from [Google AI Studio](https://aistudio.google.com/apikey), and type it or send it from your phone.
3. **Internet:** go to **Settings → Phone** if the car should stay on your phone's hotspot. Join the hotspot once in the car's Wi-Fi settings first.

Tap the floating icon or press the voice button on the steering wheel, and talk. In Park, you can drag the floating icon into the left or right edge of the screen to keep it half-hidden, or turn **Floating icon** off under **Settings → Voice & AI** so it only appears while you talk from the steering wheel.

Hold the icon or that button for your **shortcuts wheel**. It opens on the driver's side with up to 6 buttons. Tap one, or slide from the icon to it and let go. You choose the buttons under **Settings → Shortcuts**.

## What you can say

These work without internet:

| Say | What happens |
|---|---|
| "Set it to 22 degrees", "Open the driver's window 35%", "Turn on my seat ventilation" | The car does it |
| "Charge to 80%", "What is the charge limit?" | Sets or checks the car's battery charge limit |
| "Turn off wireless charger" | Switches the phone wireless charging pad on or off, and OzO reminds you if your phone is still on it when you open the door |
| "Is everything closed?" | Names every open door, window, sunroof or trunk |
| "Are the kids buckled in?", "Quiet the back seats" | Checks rear seatbelts & child locks, or moves music to the front speakers |
| "Dark mode", "Make the screen brighter" | Changes the car's screens |
| "Cluster only blind spot", "Switch camera to curb angle", "Snooze blind spot warnings" | Controls [OzO Sight](ozo-sight.md) hands-free |
| "Take me home" | Starts your navigation app |
| "Find a charger" | Lists the nearest charging stations, in Egypt |
| "Remind me to buy milk when I get home", "Set a timer for 10 minutes" | OzO says it out loud when it's time |
| "Remember I parked at B2 C14", "Where did I park?" | Saves or reads your parking bay note (and shows it with a 4-camera parking photo on your phone) |
| "What song is this?", "Save this song", "Play more like this" | Works on the song that Spotify is playing |
| "Call Mona" | Calls a favourite contact, or someone from your phone book |

These need the internet and a Gemini key:

| Say | What happens |
|---|---|
| "Where is the nearest pharmacy?" | Lists the nearest ones, and takes you to the one you name |
| "Play Tamally Maak by Amr Diab", "Play something calm" | Finds it on Spotify and plays it |
| "Will it rain tomorrow?", "Who won the match?" | Looks it up |

You can also ask in Arabic, or mix both languages.

**What it can't do:** move the seats or tilt the mirrors. It can fold the mirrors in Park.

## Settings

| Page | What is there |
|---|---|
| **Voice & AI** | Floating icon, steering-wheel button, how long OzO listens, what OzO asks first, Gemini key, offline model |
| **Home & Garage** | The garage when you get home, smart devices, eWeLink, Home Assistant |
| **Driving** | Navigation app, Home and Work, open-window warning, cooling a hot cabin, closing/venting windows with the keyfob or in the rain, recirculating air in tunnels |
| **Screens** | Light or dark, and one brightness for the main screen and the instrument cluster |
| **Phone** | Hotspot, wireless phone charger, contacts, phone remote |
| **Shortcuts** | The buttons on the shortcuts wheel and on OzO's main screen, the driver's side |
| **Car & System** | Link to the car, Start with the car, This app (light or dark, language), updates, tire pressure in psi or bar, checks |

The search at the top finds every setting. A page turns amber in the list when it needs you.

## The car on your phone

Turn on **Phone remote** under **Settings → Phone** and scan the code with your phone. One screen, in English or Arabic, shows the battery and what needs you, such as an open window. Below are the things you do most:

- Cool the car down or warm it up before you get in
- Check V2L external power load and remaining battery time, set the V2L battery floor (`15%–80%`), or set and cancel scheduled off-peak charging
- Find where you parked, or look around the car live with its 4 cameras (all 4 at once, or front, rear, left or right) if [OzO Sight](ozo-sight.md) is installed
- Send a place to the car's navigation
- Close or open the windows and the roof (including exact 25% / 50% / 75% targets), lock or unlock the doors, fold or unfold the mirrors, and check the tires and 12 V battery
- Use your smart home, the music and your own shortcuts. Before a shortcut opens a door, such as your garage, the phone asks you
- Ask OzO something

Tap a tile for more. A button tells you when the car has done it, or why it couldn't.

How your phone reaches the car:

- **On the same Wi-Fi or hotspot**, your phone talks to the car directly.
- **From anywhere**, it goes through a relay on the internet. You can use OzO's relay, [set up your own for free](https://github.com/sakromera/ozo-assist-relay), or turn this off under **Use it from anywhere**. From version 1.3.0 on, car and phone encrypt what they send, so that a relay can't read it. The [privacy policy](../PRIVACY.md#the-phone-remote) explains the details.
- **While the car sleeps**, you see where it is and how you left it. You can also send a place, which opens in the car as soon as you switch it on. You can't wake the car, unless you let it stay within reach (see below).
- **Lost your phone?** Tap **Sign out all phones**.

### Reach the car while it's off

Turn on **Reach the car while it's off** under **Settings → Phone**, in the car or on your phone. When you park on your home Wi-Fi, your phone can then still:

- See the battery, 12 V voltage, remaining standby time, whether the car is locked and the mirrors are folded, and how charging goes. It also tells you when charging has finished or stopped
- Lock or unlock the doors, and fold or unfold the mirrors (with an option to fold mirrors automatically whenever you lock from your phone)
- Look around live with the car's 4 cameras (all 4 at once, or front, rear, left or right), if [OzO Sight](ozo-sight.md) is installed. For that, the doors and the mirrors, OzO wakes the car for a minute at a time
- Open the garage and use your smart home, because the car is still online

Windows, roof and climate don't work from OzO while the car is off — BYD's body controller only moves them when the car is on, from the keyfob (hold Lock / Unlock), or via BYD's official app.

It lasts for up to 24 hours (surviving BYD's silent overnight maintenance restarts). It ends earlier if the car loses the Wi-Fi for 5 minutes, or if its 12 V battery gets low. The cameras, doors and mirrors while off need a car with BYD Sentry Mode.

### Notifications

Your phone can tell you when you've left something open: "Rear right window is open. Parked at 14:11, battery 78%." It also tells you if a tire is losing air, if the battery is low at home and the car isn't plugged in, or if the car's alarm goes off while parked within reach (saving a 4-camera snapshot when [OzO Sight](ozo-sight.md) is installed). The leave note comes about two minutes after you switch off, if the car was online then. It says how things were at that moment. Doors and the trunk aren't part of it, because they often close only after that, and if your car closes its windows when you lock it, the note reminds you of that. If you let the car stay within reach while it's off, the note says how you really left it, also if it isn't locked.

### Apple Shortcuts, Siri, and Action Button

Under **Settings → Apple Shortcuts and Siri** on your phone:

- Copy a one-tap link (`Cool cabin`, `Warm cabin`, `Close all`, or `Lock doors`) for Apple Shortcuts, Siri, or the iPhone Action Button on a paired phone. Unlocking and opening never run from a link.
- On the same Wi-Fi or hotspot, you can also create a revocable **Wi-Fi background token** for `GET/POST /api/shortcut` (`status`, `cool_cabin`, `warm_cabin`, `seal_car`, `lock_doors`, `fold_mirrors`, `unfold_mirrors`) that runs in the background without opening Safari and can be revoked anytime without signing out your phones.

1. Scan the code for **Anywhere**. Notifications don't come over the car's own Wi-Fi.
2. On an iPhone, the page has to be on your home screen. Tap **Show me** on the page and follow the steps.
3. Tap **Turn on** on the page, or under its settings.

Choose under **Settings → Phone → Tell me when I leave** whether you want this only if needed, always or never.

## Your garage door

OzO works with doors and gates that use [eWeLink](https://ewelink.cc). It asks when you get home and when you start the car there. It never opens or closes the door by itself.

1. Create a free app at [dev.ewelink.cc](https://dev.ewelink.cc) and get an access token there.
2. In the car, go to **Settings → Home & Garage → eWeLink account** and enter it. A token lasts 30 days, and OzO warns you 5 days before it ends.
3. On the same page, choose the door under **When I get home** and set your home's position.

If the controller knows whether the door is closed, the popup follows the door: **Open**, then **Stop** while it moves, then **Close**. The same button appears on the car's 360° camera screen. Look before you tap: it also closes while the car is still in the way.

You can also say "open the garage", or tap a button you made for it. If the popup has **Stop** for your door, it opens at once at home, and OzO asks you to confirm anywhere else. For other doors, it asks everywhere. You can change that under **Settings → Voice & AI → Confirm first**. OzO still asks if you say more than just that. Closing never needs a confirmation.

## The car's screens

**Settings → Screens** has the main screen and the instrument cluster in one place:

- **Light or dark** is for both screens. Automatic is light by day and dark at night. There is also a button for it, which you can add under **Shortcuts**.
- **OzO light or dark** is for OzO Assist alone (set under **Car & System → This app**, with a quick link here). Automatic is like the car.
- **Brightness** is one slider for both screens. Set it once in light mode and once in dark mode, and they keep it, even under a bridge, where the car itself would dim them.

The instrument cluster can still dip for a moment under the first bridge of the day.

## If something doesn't work

- **"Not connected":** check that Wireless ADB is on, then tap **Set up the link again** under **Car & System**.
- **OzO doesn't start with the car:** open **Car & System**. It shows whether BYD blocks it and opens BYD's list.
- **Gemini can't connect:** **Voice & AI → Gemini key** shows the reason Google gives.
- **An iPhone's hotspot disappears:** iPhones hide it after about 90 seconds. **Phone → iPhone hides its hotspot?** shows how to fix that.

## What OzO won't do

- Open the trunk, lock or unlock the doors, or fold the mirrors unless the car is in Park.
- Open windows or the sunroof above 80 km/h without asking you first.
- Open locks, doors or alarms in your home without your confirmation. For your garage door and the trunk, you choose when OzO asks.
- Trust old readings: if it doesn't know the gear or speed, it acts as if you were driving.
