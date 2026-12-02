<div align="center">

<img src="assets/motosyn_logo_lgh.png" alt="MotoSyn Logo" width="220" />


### **Turn Your Motorcycle TFT into a True Smart Cockpit.**
*Next-generation Android advanced mirroring for your motorcycle TFT — full-screen Carbit / EasyConnection projection, rock-solid connection stability, and intelligent riding features.*

<p>
  <img src="https://img.shields.io/badge/Platform-Android%2014%2B-3DDC84?style=for-the-badge&logo=android&logoColor=white" alt="Platform Android 14+" />
  <img src="https://img.shields.io/badge/Protocol-Carbit%20%2F%20EasyConnection-0078D4?style=for-the-badge" alt="Protocol Carbit / EasyConnection" />
  <img src="https://img.shields.io/badge/Connection-Ultra--Stable%20Mirroring-10B981?style=for-the-badge" alt="Connection Ultra-Stable Mirroring" />
   <!--<img src="https://img.shields.io/github/v/release/znortr/MotoSyn?style=for-the-badge&label=Latest%20Release&color=111827" alt="Latest Release" /> -->
  <a href="https://github.com/znortr/MotoSyn/releases/latest">
  <img src="https://img.shields.io/github/v/release/znortr/MotoSyn?style=for-the-badge&label=Latest%20Release&color=111827" alt="Latest Release" />
</a>
</p>

</div>

---

> [!WARNING]
> **Active Beta Release — Compatibility Notice**  
> **MotoSyn** is currently in active pre-release development. All mirroring, resolution adaptation, and connection stability pipelines have been developed and validated on the **Voge DS800X Rally**. Compatibility and behavior on TFT displays from other motorcycle manufacturers are not guaranteed yet and remain to be tested.

---

## Why MotoSyn?

> *"You don't need another proprietary navigation system—and you shouldn't have to fight to force Android Auto onto a motorcycle TFT that wasn't built for it."*

There are already plenty of great navigation and touring apps on Android. **MotoSyn** was born from a simple, rider-first idea: **keep the apps you already trust, and make them work seamlessly on your bike's TFT display.**

Instead of reinventing the wheel or relying on fragile Android Auto workarounds, **MotoSyn** delivers **boosted screen mirroring** over **Carbit / EasyConnection**—automatically projecting your favorite navigation app onto your motorcycle's dashboard in **true full-screen**. To eliminate black bars and stretched layouts, **MotoSyn dynamically switches your phone's display resolution to match the TFT's exact aspect ratio** during the session and **automatically restores your original phone resolution** as soon as you pick up your phone.

* **Your Favorite Apps, Uncompromised:** Run Google Maps, Mappy, Kurviger, Calimoto, or any preferred Android navigation app directly on your bike's screen without restricted interfaces.
* **No Android Auto Required:** Purpose-built for motorcycle TFTs using Carbit / EasyConnection protocols—no dongles, no emulators, no broken head-unit hacks.
* **Mirroring, Boosted:** Automatic connection handling, smart full-screen resolution adaptation with automatic restoration, and riding-focused utilities that turn basic screen casting into a true cockpit experience.

---

## Key Features & Riding Modes

| Feature | How It Works on the Road |
| :--- | :--- |
| **Ultra-Stable Connection & 1s Watchdog** | Stress-tested for hours of continuous riding without spontaneous drops. If an unexpected disconnection ever occurs, an active **connection watchdog automatically reconnects the TFT within 1 second** and resumes mirroring right where you left off. |
| **Standby & Auto-Resume (Fuel & Coffee Stops)** | Leave **MotoSyn** running when you turn off the ignition for refueling or a quick coffee break—with a **configurable standby timeout** in Settings. Turn the key back on within the set window and it **automatically reconnects and resumes right where you left off**. |
| **Dual Connection Workflow** | Connect to your bike in two effortless ways: tap the **large multi-function button** inside MotoSyn, or **connect directly from the navigation app** you want to use. |
| **Start Mirroring (Android Consent)** | Start screen mirroring with a single tap and confirm the **Android system consent prompt** (required by Android security policies) in the confirmation dialog. |
| **Smart TFT Resolution & Custom Detail Level** | Automatically adapts output resolution to the exact dimensions reported by your motorcycle's TFT, with a **customizable detail/scaling slider** in Settings—and **automatically restores** your phone's native resolution as soon as you **pick up your phone**, tap the **floating bubble**, or press the **power button**. |
| **Custom Motorcycle Name** | Personalize your bike's name in **Settings → Motorcycle** (e.g., `NATASHA`) so your paired HUD and motorcycle profile are immediately recognizable at a glance. |
| **Maintenance & Expiration Reminders** | Track important motorcycle deadlines—such as **insurance, tax/registration, service, or tire checks**—and get **notifications** so nothing catches you off guard. |
| **Pocket Mode (Proximity Auto-Dimming)** | Drop your phone in your jacket pocket and ride: MotoSyn automatically applies the TFT full-screen resolution and uses the **proximity sensor to black out the screen**, saving battery and preventing accidental touches. |
| **Handlebar Mode & Floating Bubble** | Mount your phone on the handlebar and use the **floating bubble** to trigger full-screen TFT resolution on demand—keeping the phone display either **active as a secondary screen** or **blacked out** to save battery and avoid glare. |
| **Floating Control Bubble & Quick App Switcher** | Switch between your favorite navigation apps without digging through standard Android menus or breaking the mirroring stream. |
| **Automatic App Cleanup (Optional via Shizuku)** | Optionally closes background navigation apps when a session ends or switches, preventing lingering GPS battery drain and background conflicts. |
| **Built-in OTA Updates** | Check for and install new **MotoSyn** GitHub releases directly from the app settings—no manual browser downloads required after initial setup. |

---

## Installation

> [!IMPORTANT]
> **Download & Install (Android 14+ Required):** **MotoSyn** requires **Android 14 (API 34) or higher**. Grab the latest APK release directly from **[MotoSyn Releases](https://github.com/znortr/MotoSyn/releases)** and follow the installation steps below.

> [!IMPORTANT]
> **Shizuku Integration Required for Advanced Features:** **MotoSyn** relies on **[Shizuku](https://shizuku.rikka.app/)** to unlock system-level capabilities without root—specifically **automatic screen resolution adaptation & restoration** for true full-screen TFT mirroring and **optional background app force-closing** to prevent navigation conflicts while riding.
>
> After installing **MotoSyn**, install and pair **Shizuku** from the Google Play Store using the in-app **SHIZUKU Instructions** guide.

### How to Install on Android 14+

1. **Verify Your Android Version:** Make sure your smartphone is running **Android 14 or newer**.
2. **Download the APK:** Open **[https://github.com/znortr/MotoSyn/releases](https://github.com/znortr/MotoSyn/releases)** on your Android device and download the latest `.apk` file from the release assets.
3. **Allow Sideloading & Security Prompts:** When launching the APK, Android 14+ enforces strict sideloading checks. Tap **Settings** in the prompt to enable **Allow from this source** for your browser or file manager, then review and confirm the security prompt for non-Play Store / pre-release apps.
4. **Install MotoSyn:** Return to the installer prompt, tap **Install**, and wait for the setup to finish before opening the app.
5. **Install & Configure Shizuku:** Download **Shizuku** from the Google Play Store, pair it via **Wireless debugging**, and follow **Settings → Shizuku & Setup → SHIZUKU Instructions** inside **MotoSyn** to authorize resolution switching (and optionally enable background app closing).

<details>
<summary><strong>Troubleshooting Sideloading & First Launch</strong></summary>

* **Option greyed out or blocked on Android 14+:** Check that no work profile, MDM policy, or restricted settings lock is blocking unknown sources, and confirm the APK downloaded completely without corruption.
* **Xiaomi / POCO / HyperOS devices:** If **Shizuku** permissions or background app closing fail after pairing, make sure **USB debugging (Security settings)** is enabled in Developer Options and notifications are allowed for **Shizuku**.

</details>

---

## First-Time Setup

You've installed **MotoSyn** and **Shizuku**—now what? Follow these steps to pair your motorcycle's TFT display, add your favorite navigation apps, and grant the required Android permissions.

### 1. Pair Your Motorcycle TFT
1. Turn on your motorcycle's ignition so the TFT display is active, then open **MotoSyn** and tap the large **`MOTORCYCLE`** multi-function button to scan the pairing QR code shown on your bike's screen. Once scanned, your motorcycle's HUD/display identifier will appear on the home screen.

   <p>
     <img src="assets/addmoto.jpg" alt="Scan motorcycle TFT QR code" width="220" />
     <img src="assets/motoscreen.jpg" alt="Motorcycle HUD paired on home screen" width="220" />
   </p>

2. *(Optional)* Give your bike a custom name: go to **Settings → Motorcycle**, tap the **pencil icon** in the top-right corner, enter a name (e.g., `NATASHA`), and tap **Save**.

   <p>
     <img src="assets/motoedit.jpg" alt="Tap pencil icon to rename motorcycle" width="180" />
     <img src="assets/motoedited.jpg" alt="Enter custom motorcycle name" width="180" />
     <img src="assets/homenewname.jpg" alt="Home screen showing renamed motorcycle" width="180" />
   </p>

---

### 2. Add Your Navigation & Riding Apps
1. On the MotoSyn home screen, tap **`Add App`** to open the app picker dialog.
2. Select the apps you want to use on your TFT (e.g., **Google Maps**, **Kurviger**, **Calimoto**, **Mappy**—you can add as many as you like), then tap **`Done`**.

   <p>
     <img src="assets/addapp.jpg" alt="Select apps in the Add App dialog" width="220" />
     <img src="assets/homeapp.jpg" alt="Added apps shown on MotoSyn home screen" width="220" />
   </p>

---

### 3. Connect & Grant Required Permissions
1. Tap to connect your motorcycle (even if the TFT is currently off, MotoSyn will stay in standby and connect automatically as soon as the bike powers on).
2. On your first connection, MotoSyn will notify you that required permissions have not been granted yet. Tap **`Open Permission Settings`**.

   <img src="assets/nopermit.jpg" alt="Missing permissions prompt in MotoSyn" width="220" />

3. Enable all listed permissions in the MotoSyn permission manager.
   > **Note on Android Security:** Due to Android system security restrictions, special permissions (such as Display Over Other Apps, Modify System Settings, or Notification Access) cannot be toggled directly inside the app. Tapping those switches will automatically redirect you to the corresponding Android system settings screen—enable the permission there and press **Back** to return to MotoSyn.

---

### 4. Configure & Authorize Shizuku (Required for Full-Screen Resolution)
MotoSyn needs a small helper to change the screen size. You do it once: after that it is no longer needed for resolution alone.

> **Need extra help?** You can also find these step-by-step instructions directly inside **MotoSyn** (**Settings → Shizuku & Setup → SHIZUKU Instructions**), as well as plenty of detailed video tutorials on **YouTube** by searching for *"Shizuku wireless debugging setup"*.

<details>
<summary><strong>SHIZUKU Instructions (Click to expand)</strong></summary>

#### What Shizuku is Used For
1. **Screen resolution change & restore:** Allows MotoSyn to adjust the phone's resolution for full-screen mirroring on the TFT. It is configured the first time and, once the required permissions are granted, it does not need to stay active for resolution alone.
2. **Force close background apps (optional):** When opening an app included in MotoSyn, it closes background processes of other included apps (useful e.g. with multiple navigation apps) to avoid conflicts or interference. Apps remain in Recents and can be reopened from there if needed.

#### First Installation
1. Install **Shizuku** from the Google Play Store.
2. Turn on **Developer options**: open **Settings → About phone** (or *About device*) and tap 7 times on **Build number** (or *Version number*, depending on phone) until *"You are now a developer"* appears. If it does not appear, repeat tapping sequence.
3. Make sure you are connected to a **Wi-Fi network**.
4. Open **Shizuku** (from MotoSyn or app drawer) and choose **Pairing** under *"Start via Wireless debugging"*: a page opens with a button to open **Developer options** → tap **Wireless debugging** to open its page (turning on the outer switch is not enough).
5. **Pair:** on the Wireless debugging page tap **Pair device with pairing code**, enter the numeric code in the Shizuku notification and confirm.
6. **Start Shizuku:** return to **Shizuku** and tap **Start**. Wait until the window shows the service is started (upon completion the window closes by itself). Shizuku is now installed and active.

#### MotoSyn Permissions
1. **Authorize Resolution (recommended/required step for resolution change):** return to MotoSyn **Settings**, open **Shizuku & Setup**, under *"Resolution permissions inclusion"* tap **Prepare** and wait for **Ready**. For resolution alone Shizuku is no longer needed (and you could even uninstall it, but keep it if you want optional services).
2. **Enable "Close apps" (optional):** requires running Shizuku service; tap switch to turn on.
   > **Note:** After a phone reboot or Wi-Fi network change, the Shizuku service may stop; in that case just restart the service (normally the pairing code does not need to be repeated—standard Android security behavior without root).

> **Xiaomi / POCO:** If the Shizuku notification does not show the code, open system **Settings → Notifications → Shizuku** and change the notification style from *"Notification shade"* to *"Android"*.
>
> **Xiaomi / Redmi / POCO / HyperOS:** To allow automatic app closing via Shizuku, enable **"USB debugging (Security settings)"** in the phone's Developer Options.

#### Troubleshooting
* **Shizuku does not start:** repeat step 4 (pair with code), then step 5.
* **Permissions say Start Shizuku first:** open **Shizuku**, tap **Start** and come back here.
* **The resolution is not applied:** open **Shizuku**, tap **Start**, then in Permissions tap **Prepare now**.
* **You changed phone or cleared MotoSyn data:** do everything again from the start.

</details>

---

## Tested Motorcycles & Call for Testers

> [!NOTE]
> **Looking for Riders & Testers!**  
> **MotoSyn** is actively seeking riders with **Carbit / EasyConnection-compatible TFT displays** to help test compatibility, validate resolution scaling, and refine the riding experience across different motorcycles. If you test **MotoSyn** on your bike, please open an **Issue** or **Discussion** with your bike model, Android version, and feedback!

| Motorcycle | Status | Notes |
| :--- | :---: | :--- |
| **Voge DS800X Rally** | ✅ Working | Primary development & daily road-testing bike; full-screen mirroring, resolution adaptation, clock, and auto-reconnect validated. |
| *Other Carbit / EasyConnection TFT Bikes* | 🧪 Testers Needed | Compatibility untested — looking for community feedback and real-world road tests. |

---

<div align="justify">

<sub>
<strong>Disclaimer:</strong> <strong>MotoSyn</strong> is an independent project crafted by a rider for riders. It is not affiliated with, endorsed by, or officially connected to Voge, Carbit, EasyConnection, or any other brands, trademarks, or protocols referenced in this repository. All product and company names remain the property of their respective owners.
</sub>

</div>
