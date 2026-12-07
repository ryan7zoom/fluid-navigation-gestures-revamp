# Fluid Navigation Gestures (2026 Revamp)

The popular **Fluid Navigation Gestures** app, fixed and updated for modern Android (tested on Android 16 / Nothing OS).

Smooth, fluid swipe gestures for Back, Home, Recents and more, drawn by the app instead of the system.

> **Open source.** Take it, change it, improve it, share it.
>
> This is a **community patch of an existing app**, not an official release. It is not affiliated with the original developer.

---

## Why this exists

The original app relied on Android's "overscan" feature to hide the system navigation. Google removed overscan in Android 11, and the app stopped working properly on new phones. This version works around that with a different method (see below).

---

## What's fixed

| Fix | What it does |
|---|---|
| **Edge back swipe can be turned off** | The "hide navigation bar" switch now also turns off the system's left/right back swipe, so it no longer overrides the app's fluid animations. |
| **Color pickers work again** | Primary color and Accent color rows could not be tapped. They never got a click listener. Fixed. |
| **Colors stay independent** | Picking a primary color no longer silently overwrites your accent color. |
| **Color dialog errors are shown** | If the color dialog fails to open, an error message is shown instead of nothing happening. |
| **Dark mode and light mode colors** | Primary and accent colors are now saved separately for dark and light mode. |
| **Automatic theme switching** | The app follows your system theme and switches colors on its own, with no restart. |
| **Landscape edges stay on the screen sides** | "Rotate triggers" is now on by default, so in landscape the edge zones stay on the left and right of the screen instead of along the top and bottom, where they blocked the quick settings panel. |
| **Keyboard no longer blocked** | "Move triggers away from keyboard" now works on modern Android. Edge zones stop above the keyboard, so you can raise the sensitivity without blocking the keys next to the edges. |

## Dark mode and light mode colors

Before, one primary and one accent color were used in both themes. A dark primary color in dark mode blended into the dark screen, so the fluid animations on the sides did not stand out.

Now each theme has its own pair:

| Theme | Primary color (default) | Accent color (default) |
|---|---|---|
| Dark mode | White | Black |
| Light mode | Black | White |

- The app follows the **system theme**. When your phone switches between dark and light, the colors switch with it.
- The Primary color and Accent color pickers edit the theme that is currently active. Change the system theme and open the picker again to set the other one.
- Your colors from older versions are kept as the light mode colors.

## Keyboard fix

A wider edge zone (higher sensitivity) makes swiping easier, but it also covers the outer keys of the keyboard (Q, P, the mic and emoji buttons), and taps on them were treated as swipes.

The app already had a **Move triggers away from keyboard** option, but it could not detect the keyboard on modern Android, so it did nothing. The keyboard is now detected through the accessibility service.

To use it:

1. Open the app and turn on **Move triggers away from keyboard**.
2. Raise the sensitivity as high as you like.

While the keyboard is open, the edge zones stop above it. Swiping back from the edges above the keyboard still works, and the keyboard keys are fully usable.

## Landscape fix

With **Rotate triggers** off, the edge zones stay on the phone's physical sides. In landscape that puts them along the top and bottom of the screen, which blocks pulling down the quick settings panel while watching a video.

**Rotate triggers** is now on by default, so the zones follow the screen sides. You can change it in the app under Advanced. If you restore a backup made with an older version, check that the setting is on.

## What works

- Left and right edge gestures with fluid animations (tested on Nothing OS, Android 16)
- Primary and accent color pickers
- Separate colors for dark and light mode, switching with the system theme
- Hide-navigation toggle that turns off the system edge-back swipe
- Keyboard detection, so the edge zones never cover the keys

## What does NOT work (yet)

- **Bottom gesture.** The system's bottom swipe and pill can't be turned off by any setting. Use extra triggers on the left and right edges instead.
- **Hiding the 3-button bar** on non-Xiaomi phones.
- **Not tested on every phone.** The steps below should work, but they have not been verified everywhere.

---

## How to install

1. Download the APK from the **Releases** page.
2. If you have the old version installed, back up your settings in the app first (More, then Backup), then uninstall it. The signing key is different, so Android won't update over it.
3. Install the new APK and restore your settings.
4. Turn on the **Accessibility service** for the app when it asks.
5. Grant the permission below. This is the step that makes the edge-back fix work.

---

## Grant the permission (one time)

The app needs one permission to change the system's gesture setting. Pick the option that matches your phone.

### Option A: Root (easiest)

Install a root manager such as **KernelSU** and give the app root permission from it. No commands needed.

### Option B: Wireless debugging (no PC, no root)

> Not guaranteed on every phone. This is the process I followed.

1. Settings, then About phone, then tap **Build number** 7 times to enable Developer options.
2. Open Developer options and turn on **Wireless debugging**.
3. Tap **Pair device with pairing code**.
4. Install an on-device ADB app (for example **LADB**), enter the pairing code and port, and connect.
5. Run:

```
pm grant com.fb.fluid android.permission.WRITE_SECURE_SETTINGS
```

### Option C: ADB from a PC

```
adb shell pm grant com.fb.fluid android.permission.WRITE_SECURE_SETTINGS
```

---

## How to use

1. Open the app and turn on the **hide navigation bar** switch.
2. The system's left and right back swipe stops working, and the app's gestures take over.
3. Set up your triggers. Put your extra actions on the left and right edges.
4. Pick your Primary and Accent colors for dark mode and for light mode.

To go back to normal, turn the switch off.

---

## How it works

Android lets you scale the size of the back-swipe zone with two hidden settings:

```
back_gesture_inset_scale_left
back_gesture_inset_scale_right
```

Setting both to `0` makes the zone zero pixels wide, so the system never sees the swipe and the app can use it. Turning the switch off sets them back to `1.0`. Writing these settings needs the `WRITE_SECURE_SETTINGS` permission, which is why the grant step above is needed.

The color fix is a one-line change in the code that attaches click listeners to settings rows. Rows that had a handler function but no click action of their own were being skipped.

Dark and light colors work by reading the system theme every time a color is read or saved. Dark mode uses its own saved values (`primary_color_dark` and `accent_color_dark`), and light mode keeps the original ones (`primary_color` and `accent_color`). When the system theme changes, the app re-applies the colors to the animations.

---

## Important: reset if something goes wrong

The setting is saved by Android, **not** by the app. If you uninstall the app (or it crashes) while the switch is on, your back swipe stays disabled. Fix it with:

```
settings put secure back_gesture_inset_scale_left 1.0
settings put secure back_gesture_inset_scale_right 1.0
```

(Run through ADB or root, same as the grant step.) Easier: **turn the switch off before you uninstall.**

---

## Compatibility

- Tested: Nothing OS on Android 16
- Should work on other Android 11+ phones with gesture navigation
- Phones that restyle navigation heavily may behave differently. Please open an issue and tell me your phone and Android version.

---

## Build it yourself (apply the patches)

All changes are in the `patches/` folder, made against the decoded app with [apktool](https://apktool.org). Apply them in this order:

1. `fng-fixes.patch`: edge back swipe, color pickers, independent colors, color dialog errors
2. `fng-darkmode.patch`: dark and light mode colors
3. `fng-keyboard.patch`: keyboard detection
4. `fng-rotation.patch`: Rotate triggers on by default

```
apktool d FluidNavigationGesture-arm64.apk -o src
cd src
patch -p1 < ../patches/fng-fixes.patch
patch -p1 < ../patches/fng-darkmode.patch
patch -p1 < ../patches/fng-keyboard.patch
patch -p1 < ../patches/fng-rotation.patch
cd ..
apktool b src -o patched.apk
zipalign -p 4 patched.apk aligned.apk
apksigner sign --ks my-key.jks --out FluidNavigationGesture-fixed.apk aligned.apk
```

Sign the APK with **your own key** before installing. Never publish a key.

The files that changed:

- `ui/g/b/u$f$b.smali`: the hide-navigation switch also sets the two back-gesture settings
- `ui/g/c/v.smali`: color rows now get a click listener
- `ui/g/b/j0$j$b.smali`: picking a primary color no longer overwrites the accent color
- `ui/g/b/k$d$b.smali`: shows an error message if the color dialog fails to open
- `utils/preferences/h.smali`: primary and accent colors are read and saved per theme (dark or light), and Rotate triggers defaults to on
- `services/b$x0.smali`: the animations update when a dark mode color is changed
- `services/b.smali`: the animations update when the system theme changes
- `services/d/a.smali`: the keyboard is detected through the accessibility service
- `services/b$q.smali`: gives the keyboard detector the accessibility service
- `res/xml/accessibility_config.xml`: lets the service see the keyboard window

## Contributing

Pull requests are welcome. Ideas that would help most:

- A working way to disable the bottom gesture
- Making the edge zones usable in the recents screen without covering the neighboring app cards
- Letting slightly diagonal swipes from the edge count as back swipes
- A built-in permission-grant helper
- Testing on more phones

## Credits

- **paprikanotfound**, the original developer of Fluid Navigation Gestures.
