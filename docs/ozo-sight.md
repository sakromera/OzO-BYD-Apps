# OzO Sight

Shows the camera on the side you're turning to while you signal, on the main screen and behind the steering wheel. It works with or without Kinex. [Download and install](../README.md#install)

## How it works

- The picture appears when you signal and stays until the signal stops. If you tap the stalk the other way just to cancel, it closes without showing the other side. If you really change sides, it follows after half a second.
- When the car's own blind-spot warning sees a car beside you, that side's camera opens by itself, even if you don't signal. The border is **amber**, and turns **red** if you signal toward that car. Under **When it opens** you can turn that off, choose from which speed it opens, or keep automatic blind-spot warnings behind the steering wheel only (always, or below a city speed) so your navigation map on the main screen stays uncovered. It needs a car with blind-spot detection, switched on in the car's settings.
- When the center screen is rotated to portrait, the picture automatically reshapes into a clean top or bottom card without covering the status bar or climate bar. An optional **Night rain anti-glare** mode under **Picture & arrows** softens harsh headlight bloom on wet nights.
- With the hazard lights on, it shows both sides.
- It disappears in reverse and whenever BYD's own 360° camera is open, so that it never covers it.
- When something is close in front of you at low speed, it shows the front camera by itself. At low speed (`< 20 km/h`), parking sensors light up only the corner or side where an obstacle is and show the closest distance in `cm`. You can turn any of these off under **When it opens**.
- While parked, if the car's Door-Open Warning (DOW) radar spots an approaching cyclist, scooter, or car alongside you, that side's camera opens with a red border **before** anyone opens a door, and stays open until the danger passes.
- When paired with [OzO Assist](ozo-assist.md), it also feeds live surround-camera snapshots and 1-minute live video streams to your phone while parked, and lets you switch blind-spot modes, angles, or snooze warning popups by voice or from the shortcuts wheel.

## Settings

Open **OzO Sight**. Every change saves by itself, and the search at the top finds any setting in English or Arabic. On visual pages, the preview on the side shows both screens at once; finer adjustments sit inside a collapsible section at the bottom of each page.

| Page | What is there |
|---|---|
| **Where it shows** | Which screens to use, layout style (`Half screen`, `Corner windows`, `Driver-side window`, `Round pods`), saved layouts, and exact size or position. For movable windows (`Corner windows`, `Driver-side window`, `Round pods`), drag the window in the preview to move it. |
| **Cameras** | Which camera and angle to show for Left signal, Right signal, and Hazard lights, plus zoom, framing, and fisheye correction |
| **When it opens** | From which speed it opens, blind-spot warning auto-open, close-obstacle front camera, tight slow turns, and door-open view in Park |
| **Picture & arrows** | Border colors, moving direction arrows, corner badge, brightness, and automatic night comfort |
| **Car & System** | Link to the car, Start with the car, Light or dark, Language, updates, backup, and reset |

**Try it while parked:** pick **Left**, **Right**, or **Hazard** in the preview panel and tap **Test** (in Park). You can change angles, zoom, and colors live while the camera is open, then tap **Stop**.

## If something doesn't work

- **"Not running":** check that Wireless ADB is on and tap **Start again** under **Car & System**. If the car asks, tick **Always allow**.
- **No picture after the car was off:** BYD blocks new apps from starting with the car. The app warns you about it and opens BYD's list under **Car & System**.
- **The picture is on the wrong screen or in the wrong place:** open **Where it shows → Fine-tune size, position & touch** and tap **Reset screen positions** twice, or tap **Reset all OzO Sight settings** twice under **Car & System → Troubleshooting & Reset**.

## Good to know

The picture helps you see more, but it can be late, dark or missing. A border that isn't amber or red doesn't mean the lane is clear. Always check your mirrors and look over your shoulder.
