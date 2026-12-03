# Ripple FAQ

Short answers to the questions people ask most. The full FAQ with an Android and iPhone feature table is on the [website](https://ripplefocus.github.io/en/faq/?ref=gh-faq).

## Can an app blocker be made impossible to turn off?
Not on a phone, because settings, uninstall and the passcode all live on the same device. What works is making the undo slow, or giving the key to someone else. In Ripple, tightening a rule applies right away. Loosening a rule, turning off protection or uninstalling means waiting through a countdown first (15 minutes by default, longer for short video apps), or entering an unlock code. With strict mode on, only the unlock code works, and you can give that code to a friend or parent.

## Does changing the phone clock reset my limits?
No. Timers follow the device uptime, so changing the clock or time zone does nothing.

## The Accessibility switch is grayed out after I install the APK
Android 13 and newer restrict settings for apps installed from outside a store. Open Settings, Accessibility, Downloaded apps, Ripple, and tap the grayed switch once so Android shows the restricted setting message. Then open Settings, Apps, Ripple, tap the three dot menu and choose Allow restricted settings. Go back and turn Ripple on. On some phones the three dot menu is at the bottom of the app info page. Step by step with screenshots: [keep-alive guide](https://ripplefocus.github.io/en/keep-alive-guide/?ref=gh-faq).

## Blocking stops after a few hours or overnight
Some phone makers stop background apps aggressively. Set battery use for Ripple to Unrestricted (the wording differs by brand) and keep Ripple out of the auto sleep lists. The [keep-alive guide](https://ripplefocus.github.io/en/keep-alive-guide/?ref=gh-faq) has the steps for Samsung, Xiaomi, OnePlus and Pixel.

## Why are Accessibility Service and Device Administrator needed?
The Accessibility Service sees which app is in front so a blocked one can be sent back to the home screen. Device Administrator makes uninstalling Ripple wait for the countdown or the unlock code. Ripple also draws the block screen over other apps.

## Why is it not on Google Play?
Google Play limits both of those permissions for apps like this, so Ripple is shared as a signed APK through GitHub Releases. You can follow new versions with Obtainium.

## How do I check the APK is the real one?
The release notes list the file name, size and SHA-256 of the APK. Compare it with `sha256sum ripple-vX.Y.Z.apk` (or `shasum -a 256` on a Mac). Every release is signed with the same certificate, so updates install over the old version.

## Can a parent manage a child's phone remotely?
No. There is no remote management and no parent app. You set the rules on the child's phone once, then keep the unlock code yourself.

## Is it open source?
No.
