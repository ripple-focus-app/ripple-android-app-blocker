<p align="center"><img src="assets/logo.png" width="96" alt="Ripple app icon"></p>

# Ripple: a free Android app blocker where turning it off takes a wait

Ripple limits the apps you pick, and it makes the off switch slow. Loosening a limit, pausing protection or uninstalling Ripple means waiting through a countdown, or entering an unlock code that someone else holds. It is for people who keep switching their own limits off, and for parents setting up a child's phone.

Free. No ads, no account, no subscription. Android 8.0 and up. Rules and usage stay on the phone.

[![Get it on Obtainium](assets/badge_obtainium.png)](https://apps.obtainium.imranr.dev/redirect?r=obtainium://app/%7B%22id%22%3A%22com.slowisle.app%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2Fripplefocus%2Fripplefocus.github.io%22%2C%22author%22%3A%22ripplefocus%22%2C%22name%22%3A%22Ripple%22%7D)

## Install

Ripple is not on Google Play yet. Install the signed APK from GitHub Releases.

1. Direct download: [latest APK](https://github.com/ripplefocus/ripplefocus.github.io/releases/latest). The release notes list the SHA-256 of the file, so you can check it with `sha256sum` or `shasum -a 256` before installing.
2. Automatic updates: open Obtainium, tap Add App, paste `https://github.com/ripplefocus/ripplefocus.github.io`, tap Add. Every release is signed with the same certificate, so an update installs over the old version and keeps your rules. The Obtainium badge above fills this in for you.
3. Website with screenshots and the full feature list: [ripplefocus.github.io/en](https://ripplefocus.github.io/en/?ref=gh-readme)

## What it does

- Daily time limit per app, with different limits for each weekday
- Open count limit per app, and a short wait before a limited app opens
- Take a Break: use an app for a while, then a forced rest
- Schedules, and one daily total shared by all limited apps
- Quick focus: one tap to keep only your focus apps open for 25 minutes up to 2 hours
- Blocks Shorts, Reels and similar feeds while leaving chats and long videos alone
- Blocked websites, including in the OPPO built-in browser
- Timed pause: pause blocking for 10 minutes up to 3 hours and it turns itself back on. A short wait comes first and pauses are capped at 3 hours a day, so it does not turn into a way out
- Strict mode: only an unlock code held by someone else can loosen rules, with at most 3 successful unlocks a day
- Uninstall protection on Android 11 and up
- Changing the phone clock does not reset your limits
- Split screen, floating windows and picture in picture are blocked too
- On a tablet with an external display, apps are blocked on both screens
- Usage calendar, plus sleep sounds and slow breathing on the block screen
- In-app limit for WeChat Search, so searches inside WeChat are sent back when it is on
- While Anti-Uninstall or Focus Mode is on, the system's autostart and background control pages can't be opened (vivo, OPPO, OnePlus, Xiaomi), and vivo Private Space is blocked during Complete Lock
- Advanced Protection comes back faster after the phone restarts
- Each app can be set to Only usable at these times, for example 09:00 to 12:00. It works with the daily limit: inside the window the app is usable up to its limit, outside it can't be opened. Default is all day
- Built-in Wireless pairing in Enhanced Guard works on Android 12 and older
- Special days: pick a range of dates and those days follow the weekday you choose, for schedules and per-weekday limits. Useful for make-up workdays and school breaks
- Focus Mode can run until an end date you pick, up to 90 days, and a running long focus can be extended
- Uninstall protection also covers Force stop on the Huawei and Honor battery details page, the Xiaomi built-in cleaner (only when Ripple is ticked) and End background running on the vivo battery page
- v0.1.42 fixes: Open After Limit keeps its confirm button on screen when many apps are allowed, WeChat Scan and pay from a home screen shortcut work after the daily open limit is used up, vivo app encryption no longer triggers the Private Space block page, and uninstall protection covers Force stop on the new Xiaomi HyperOS app details page
- v0.1.43: local 7-day usage suggestions for daily limits and focus schedules (never loosening existing rules), System Settings blocked during restricted periods and whole-phone rest breaks (with temporary access for Ripple's own setup flows, or configurable in the app list), stronger floating window, split-screen and app overlay blocking with audio pause, Anti-Uninstall blocking of Reset app preferences / Restore defaults confirmation dialogs, and a fix for text-only custom entries in reason review
- v0.1.44: fixed today's usage for each app resetting to 0 minutes after the Ripple process is killed or restarted, and added 4 hours, 8 hours and 12 hours to the Wait a while duration (options are now 15 minutes, 30 minutes, 1 hour, 2 hours, 4 hours, 8 hours and 12 hours)

## Why it asks for three permissions

| Permission | Why |
| --- | --- |
| Accessibility Service | Sees which app is in front, so a blocked one can be sent back to the home screen |
| Display over other apps | Draws the block screen on top of the blocked app |
| Device Administrator | Makes uninstalling Ripple wait for the countdown or the unlock code |

The Accessibility Service and Device Administrator are also the reason Ripple is shared as an APK for now.

## Privacy

No ads and no account. Rules and usage stay on the phone. Ripple sends one anonymous count a day, with the app version and a random ID, and nothing about what you do on the phone. [Privacy policy](https://ripplefocus.github.io/privacy/?ref=gh-readme).

## Limits

- It is not open source.
- The iPhone version is older and only has schedules, no pause and no daily limits yet.
- There is no remote management and no parent app. Rules are set on the phone itself.
- Some phones stop background apps aggressively. If blocking stops after a while, check the battery settings for Ripple. Reports from different phone models are welcome.

## Feedback

Open an issue on this repository, read the [short FAQ](FAQ.md), or the [full FAQ](https://ripplefocus.github.io/en/faq/?ref=gh-readme). Guides from the developer are at [ripple-focus-app.github.io](https://ripple-focus-app.github.io/?ref=gh-readme).
