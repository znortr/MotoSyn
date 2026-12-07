<div align="center">

<img src="assets/motosyn_logo_lgh.png" alt="MotoSyn Logo" width="220" />


### MotoSyn Turn your motorcycle TFT into a true smart cockpit.

*Next-generation Android mirroring for your motorcycle TFT — full-screen Carbit / EasyConnection projection, rock-solid connection, and smart riding features.*

<p>
  <img src="https://img.shields.io/badge/Platform-Android%2014%2B-3DDC84?style=for-the-badge&logo=android&logoColor=white" alt="Platform Android 14+" />
  <img src="https://img.shields.io/badge/Protocol-Carbit%20%2F%20EasyConnection-0078D4?style=for-the-badge" alt="Protocol Carbit / EasyConnection" />
  <img src="https://img.shields.io/badge/Connection-Ultra--Stable%20Mirroring-10B981?style=for-the-badge" alt="Connection Ultra-Stable Mirroring" />
  <a href="https://github.com/znortr/MotoSyn/releases/latest">
    <img src="https://img.shields.io/github/v/release/znortr/MotoSyn?style=for-the-badge&label=Latest%20Release&color=111827" alt="Latest Release" />
  </a>
</p>

</div>

---

> [!WARNING]
> **Beta version — compatibility notice**
> **MotoSyn** is still in development. Everything has been built and tested on the **Voge DS800X Rally**. It may **not work** on TFT screens from other motorcycle brands yet. We are actively looking for testers (see [Tested motorcycles](#tested-motorcycles--we-need-testers)).

---

## Table of contents

- [What is MotoSyn? (in plain words)](#what-is-motosyn-in-plain-words)
- [What you need before starting](#what-you-need-before-starting)
- [Features at a glance](#features-at-a-glance)
- [Installation (5 simple steps)](#installation-5-simple-steps)
- [First-time setup](#first-time-setup)
- [Setting up Shizuku (needed for full-screen)](#setting-up-shizuku-needed-for-full-screen)
- [Tested motorcycles & we need testers](#tested-motorcycles--we-need-testers)
- [Quick troubleshooting](#quick-troubleshooting)
- [Disclaimer](#disclaimer)

---

## What is MotoSyn? (in plain words)

**MotoSyn shows your phone's navigation app on your motorcycle's dashboard screen — full screen, no black bars.**

You already have great navigation apps on your phone (Google Maps, Kurviger, Calimoto, Mappy…). MotoSyn **does not replace them**: it simply **projects them onto your bike's TFT display**, exactly as they appear on your phone, but adapted to fit the screen perfectly.

**How it works, in one sentence:** MotoSyn connects to your motorcycle's TFT using the same protocol the bike already supports (**Carbit / EasyConnection**), mirrors your phone screen, and **temporarily adjusts your phone's resolution** so the image fills the TFT without stretching. As soon as you pick up your phone, the original resolution comes back automatically.

**Why not Android Auto?** Because motorcycle TFTs are not built for it, and forcing it usually requires dongles, emulators, or fragile tricks. MotoSyn is built specifically for the Carbit / EasyConnection protocol — **no dongles, no hacks**.

> **New to all this?** You don't need to understand the technical details. Just follow the [installation steps](#installation-5-simple-steps) and the [first-time setup](#first-time-setup). If something is unclear, open an **Issue** — we're happy to help.

---

## What you need before starting

Make sure you have all of these:

| ✅ | What you need | Why |
| :---: | :--- | :--- |
| 📱 | A phone with **Android 14 or newer** | MotoSyn only works on Android 14+. Check in *Settings → About phone → Android version*. |
| 🏍️ | A motorcycle with a **Carbit / EasyConnection TFT screen** | This is the screen MotoSyn projects onto *(widely used by most Chinese motorcycle brands, such as Voge, CFMOTO, QJMotor, Benelli, Zontes, Kove, etc.)*. |
| 🧩 | **Shizuku** app installed | A small free helper app that lets MotoSyn change your phone's screen resolution. It's set up once and then mostly forgotten. |
| 🌐 | An internet & **temporary Wi-Fi connection** | Internet to download the app and updates, plus **Wi-Fi only once** during initial Shizuku pairing (not needed while riding). |

> [!IMPORTANT]
> **Why Shizuku?** Android does not allow normal apps to change the screen resolution for security reasons. Shizuku is a well-known, open-source helper that grants this permission **without rooting your phone**. MotoSyn uses it only for: (1) **changing/restoring the screen resolution**, and (2) optionally **closing background apps** to avoid navigation conflicts.

---

## Features at a glance

| Feature | What it does for you |
| :--- | :--- |
| **Rock-solid connection** | If the connection ever drops, MotoSyn **reconnects automatically within 1 second**. |
| **Standby & auto-resume** | Turn off the bike for fuel or coffee: MotoSyn waits (timeout you can set) and **reconnects automatically** when you turn the key back on. |
| **Two ways to connect** | Tap the big button inside MotoSyn, **or** connect directly from your navigation app. |
| **Start mirroring** | One tap + confirm the **Android security prompt** (required by Android). |
| **Smart full-screen fit** | MotoSyn **automatically reads the screen dimensions reported by your TFT** and adapts the image to fit — **no manual measurements needed, no black bars, no stretching**. Your phone's resolution is **restored automatically** when you pick up the phone, tap the floating bubble, or press the power button. |
| **Custom motorcycle name** | Give your bike a name (e.g. `NATASHA`) in *Settings → Motorcycle*. |
| **Maintenance reminders** | Get notified about **insurance, road tax, and technical inspection** — so you never forget. |
| **Pocket Mode** | Phone in your jacket pocket: MotoSyn uses the **proximity sensor to automatically switch to full-screen TFT resolution and turn the phone's screen off**, saving battery and preventing accidental touches. |
| **Handlebar Mode + floating bubble** | Phone on the handlebar: use the **floating bubble** to switch to full-screen on demand, keeping the phone screen on or off as you prefer. |
| **Quick app switcher** | Jump between your navigation apps **without breaking the mirroring**. |
| **Optional app cleanup (via Shizuku)** | When you switch to another navigation app from the home screen, MotoSyn **automatically closes the previous one** (e.g., opening OsmAnd closes Google Maps) to save battery and prevent navigation conflicts if you forget to close it. |
| **Built-in updates** | Check and install new MotoSyn versions **directly from the app** — no manual downloads. |

---

## Installation (5 simple steps)

> [!IMPORTANT]
> Download the latest APK from **[MotoSyn Latest Release](https://github.com/znortr/MotoSyn/releases/latest)** and follow the steps below.

**Step 1 — Check your Android version**
Go to *Settings → About phone* and make sure it says **Android 14** or newer.

**Step 2 — Download the app**
Open **[MotoSyn Latest Release](https://github.com/znortr/MotoSyn/releases/latest)** on your phone and download the latest `.apk` file under *Assets*.

**Step 3 — Allow installation**
Android will warn you that the app comes from outside the Play Store. Tap **Settings** in the warning, enable **Allow from this source**, then confirm the security prompt. *(This is normal for apps not distributed through the Play Store.)*

**Step 4 — Install MotoSyn**
Go back to the installer, tap **Install**, and wait for it to finish. Then open the app.

**Step 5 — Install and set up Shizuku**
Download **Shizuku** from the Google Play Store, pair it via **Wireless debugging**, and follow **Settings → Shizuku & Setup → SHIZUKU Instructions** inside MotoSyn. *(Full walkthrough in the [Shizuku section](#setting-up-shizuku-needed-for-full-screen).)*

<details>
<summary><strong>Installation problems? Click here</strong></summary>

- **"Install" button greyed out on Android 14+:** check that no work profile, company policy (MDM), or restricted setting is blocking unknown sources. Also make sure the APK downloaded completely.
- **Xiaomi / POCO / HyperOS:** if Shizuku permissions or background app closing don't work after pairing, enable **USB debugging (Security settings)** in Developer Options, and allow notifications for **Shizuku**.

</details>

---

## First-time setup

You installed MotoSyn and Shizuku — now let's connect your bike and add your apps. **Three easy parts.**

### Part 1 — Pair your motorcycle's TFT

1. **Turn on the bike's ignition** so the TFT screen is on.
2. Open **MotoSyn** and tap the big **`MOTORCYCLE`** button.
3. **Scan the QR code** shown on your bike's screen.
4. Done: your bike's name/ID now appears on the MotoSyn home screen.

   <p>
     <img src="assets/addmoto.jpg" alt="Scan the TFT QR code" width="220" />
     <img src="assets/motoscreen.jpg" alt="Bike paired on the home screen" width="220" />
   </p>

**Optional — give your bike a name:**
*Settings → Motorcycle* → tap the **pencil icon** (top right) → type a name (e.g. `NATASHA`) → **Save**.

   <p>
     <img src="assets/motoedit.jpg" alt="Tap the pencil icon" width="180" />
     <img src="assets/motoedited.jpg" alt="Type the custom name" width="180" />
     <img src="assets/homenewname.jpg" alt="Home screen with the new name" width="180" />
   </p>

### Part 2 — Add your navigation apps

1. On the MotoSyn home screen, tap **`Add App`**.
2. Select the apps you want on the TFT (e.g. **Google Maps**, **Kurviger**, **Calimoto**, **Mappy** — add as many as you like).
3. Tap **`Done`**.

   <p>
     <img src="assets/addapp.jpg" alt="Select apps" width="220" />
     <img src="assets/homeapp.jpg" alt="Apps on the home screen" width="220" />
   </p>

### Part 3 — Connect and grant permissions

1. **Tap to connect** your motorcycle. *(If the TFT is off, MotoSyn stays in standby and connects automatically when you turn the bike on.)*
2. On the **first connection**, MotoSyn will tell you that some permissions are missing. Tap **`Open Permission Settings`**.

   <img src="assets/nopermit.jpg" alt="Missing permissions prompt" width="220" />

3. **Turn on all the listed permissions** in the MotoSyn permission manager.

> **Why does Android send me to another screen?** Some permissions (like *Display over other apps*, *Modify system settings*, *Notification access*) are protected by Android and **cannot be switched on inside the app**. Tapping the switch opens the correct Android settings page: turn it on there, then press **Back** to return to MotoSyn. This is normal Android behaviour, not a bug.

---

## Setting up Shizuku (needed for full-screen)

Shizuku is a small helper app that lets MotoSyn change your phone's screen size. **You set it up once** — after that, for resolution changes alone, you don't need to keep it running.

> **Need more help?** The same step-by-step guide is inside MotoSyn: **Settings → Shizuku & Setup → SHIZUKU Instructions**. You can also find many video tutorials on YouTube by searching *"Shizuku wireless debugging setup"*.

> **Do I need Wi-Fi while riding? (How Shizuku & Wi-Fi work)**
> * **Wi-Fi is required ONLY during setup:** Android requires a Wi-Fi connection to pair and start Shizuku via *Wireless debugging*. Once you tap **Prepare** in MotoSyn and see **Ready**, you can **disconnect from Wi-Fi immediately**—you do not need Wi-Fi on the road.
> * **Screen resolution works completely offline:** Once the one-time setup is done, MotoSyn changes and restores your screen resolution on mobile data or offline, even if Shizuku stops or you reboot your phone.
> * **When you might need Wi-Fi again:** Only if you use the optional **"Close apps"** feature and your phone reboots (Android stops Shizuku on reboot; to restart it via *Wireless debugging*, briefly connect to any Wi-Fi network or another phone's hotspot and tap **Start** in Shizuku).

<details>
<summary><strong>SHIZUKU instructions (click to expand)</strong></summary>

#### What Shizuku is used for

1. **Change and restore the screen resolution:** lets MotoSyn fit your phone screen perfectly onto the TFT. Set up once, then it doesn't need to stay active for this.
2. **Optional — close background apps:** when you open one of your navigation apps, MotoSyn can close the other navigation apps running in the background, to avoid conflicts. Closed apps stay in *Recents* and can be reopened.

#### First installation (once only)

1. Install **Shizuku** from the Google Play Store.
2. **Turn on Developer Options:** go to *Settings → About phone* and tap **Build number** 7 times, until you see *"You are now a developer"*. If nothing appears, tap a few more times.
3. **Connect to a Wi-Fi network** *(required by Android — Wireless Debugging will not work on mobile data alone)*.
4. Open **Shizuku** and choose **Pairing** under *"Start via Wireless debugging"*. A page opens with a button to open **Developer options** → tap **Wireless debugging** to open its page. *(Turning on the outer switch is not enough — you must open the page.)*
5. **Pair:** tap **Pair device with pairing code**, type the numeric code shown in the Shizuku notification, and confirm.
6. **Start Shizuku:** go back to Shizuku and tap **Start**. Wait until it says the service is running (the window closes by itself). Done — Shizuku is active.

#### MotoSyn permissions

1. **Authorize resolution (recommended):** back in MotoSyn → *Settings → Shizuku & Setup* → under *"Resolution permissions inclusion"* tap **Prepare** and wait for **Ready**. For resolution alone, Shizuku is no longer needed (you could even uninstall it — but keep it if you want the optional features).
2. **Enable "Close apps" (optional):** requires the Shizuku service running. Tap the switch to turn it on.

> **Note:** after a phone restart or a Wi-Fi network change, the Shizuku service may stop. Just restart it — usually you don't need to repeat the pairing code. This is standard Android behaviour without root.

> **Xiaomi / POCO:** if the Shizuku notification doesn't show the code, go to *Settings → Notifications → Shizuku* and change the style from *"Notification shade"* to *"Android"*.
>
> **Xiaomi / Redmi / POCO / HyperOS:** to allow automatic app closing via Shizuku, enable **"USB debugging (Security settings)"** in Developer Options.



#### Troubleshooting

- **Shizuku doesn't start:** repeat steps 4–5 (pair with code), then step 6.
- **Permissions say "Start Shizuku first":** open Shizuku, tap **Start**, come back.
- **Resolution is not applied:** open Shizuku → **Start** → then in Permissions tap **Prepare now**.
- **You changed phone or cleared MotoSyn data:** do everything again from the start.

</details>

---

## Tested motorcycles & we need testers

> [!NOTE]
> **Riders wanted!** MotoSyn is looking for riders with **Carbit / EasyConnection-compatible TFT displays** to test compatibility on different bikes. If you try MotoSyn on your motorcycle, please open an **Issue** or **Discussion** with your bike model, Android version, and feedback.

| Motorcycle | Status | Notes |
| :--- | :---: | :--- |
| **Voge DS800X Rally** | ✅ Working | Development and daily test bike. Full-screen mirroring, resolution adaptation, clock, and auto-reconnect are validated. |
| *Other Carbit / EasyConnection TFT bikes* | 🧪 Testers needed | Compatibility untested — we need community feedback and real road tests. |

---

## Quick troubleshooting

| Problem | Quick fix |
| :--- | :--- |
| Can't install the app (greyed-out button) | Check work profiles, company (MDM) policies, or restricted settings. Re-download the APK. |
| Screen resolution looks stuck or wrong | Press your phone's **power button** (screen off, then back on) — native resolution is restored immediately. |
| I'm stuck: the app crashed and I have the wrong resolution or a black screen | RRestart the phone normally. You don't need Shizuku and you don't need to reinstall: at the lock screen dimming is already off (full brightness) and the native resolution comes back on its own in about 50 seconds, even before you unlock. Want it back instantly? Press the power button (screen off, then on). |
| Shizuku won't start | Repeat the pairing-with-code step, then tap **Start**. |
| Resolution doesn't change | Open Shizuku → **Start** → in Permissions tap **Prepare now**. |
| Stopped working after a restart | Restart the Shizuku service (usually no need to re-pair). |
| Xiaomi/POCO: no pairing code | *Settings → Notifications → Shizuku* → style *"Android"*. |
| Xiaomi/POCO: app closing doesn't work | Enable **USB debugging (Security settings)**. |

---

## Disclaimer

<sub>
<strong>MotoSyn</strong> is an independent project made by a rider for riders. It is not affiliated with, endorsed by, or officially connected to Voge, Carbit, EasyConnection, or any other brand, trademark, or protocol mentioned in this repository. All product and company names remain the property of their respective owners.
</sub>
