<p align="center">
  <img src="./repository-open-graph-template.png" alt="SideStore Fixed Login" width="700">
</p>

# SideStore Fixed Login (`-20970` / `-29004` / 503) + + LiveContainer bundle builds (pinned and nightly)

[![Downloads](https://img.shields.io/github/downloads/GordonFreem3n/sidestore-login-fix/total)](https://github.com/GordonFreem3n/sidestore-login-fix/releases)
![Build](https://img.shields.io/github/actions/workflow/status/GordonFreem3n/sidestore-login-fix/compilar.yml)
![iOS](https://img.shields.io/badge/iOS-27.2.1%20tested-blue)
![Forks](https://img.shields.io/github/forks/GordonFreem3n/sidestore-login-fix)

Unofficial patched build of [SideStore](https://github.com/SideStore/SideStore) that works around the Apple ID sign-in errors `-20970` and `-29004`. It is not guaranteed to work: Apple can still reject you.


 **Quick download:** You can download the prebuilt `.ipa` from the **[Releases](../../releases)** tab of this repository, or build it yourself using **GitHub Actions** (Step 1).

 The `.ipa` files are **unsigned** and are not official releases. If you get `503 / bad response from the server`, apply the `SideSign Config` JSON from Step 4.2.

---

## What does this patch fix?

Apple tightened its login and signing validation, causing three different errors:

1. **`-20970` (installation / login):** Rejected because the app does not identify itself as a legitimate tool (Xcode).
   - **Code fix:** Applies [SideStore/SideSign PR #14](https://github.com/SideStore/SideSign/pull/14) by *olivame*, which adds `Xcode`, `com.apple.dt.Xcode`, `com.apple.gs.xcode.auth`, and fixes the empty serial number.
2. **`-29004` (identity rejected):** Apple rejects the authentication attempt and does not retry with new identities.
   - **Code fix:** Adds the retry logic (up to 6 attempts rotating identities) inspired by *Project516*'s work.
3. **"Failed to sign in, there was a bad response from the server" (HTTP 503):**
   - Occurs even with the patched build when the `User-Agent` / Client-Info uses newer versions (`OS X 26.6` / `Xcode/26.0`) or is missing a build number.
   - **Config fix:** Replace the `SideSign Config` JSON with a valid macOS/Xcode build (`10.15.7; 19H15` + `Xcode/12.0`) and reset the Anisette state.


## Which file should I download? 

| File | What it is | Sign-in fix |
|---|---|---|
| `SideStore.ipa` | SideStore only | this repo's |
| `LiveContainer-SideStore-fija.ipa` | LiveContainer + SideStore, pinned versions | this repo's |
| `LiveContainer-SideStore-nightly.ipa` | LiveContainer + SideStore, latest code at build time | LiveContainer's own |

The nightly build uses LiveContainer's own fix: don't apply the Step 4.2 JSON to it unless sign-in fails.

Both LiveContainer builds were tested on iPhone 18 Pro, iOS 27.2.1: sign-in and Refresh All work with WireGuard.

In LiveContainer builds, follow Step 3 and remember to turn on the EMProxy server and start it from Developer Options.

If you already have LocalDevVPN, you can probably skip the WireGuard steps (not tested).

To build them yourself, fork the repo, enable Actions and run the matching workflow
---

## Step 1: Build your own `.ipa` (optional, GitHub Actions)

If you downloaded a file from **[Releases](../../releases)**, skip to Step 2.

1. Fork this repository.
2. Go to the **Actions** tab and enable workflows if GitHub asks.
3. Pick a workflow:
   - **Compilar SideStore con arreglo**: SideStore only.
   - **Compilar LiveContainer + SideStore**: builds both the pinned and nightly versions.
4. Click **Run workflow** → **Run workflow** and wait for the green checkmark.
5. Open the run and download from **Artifacts**:
   - `SideStore-arreglado`, or
   - `LiveContainer-SideStore-fija` / `LiveContainer-SideStore-nightly` (ignore the `sidestore-para-lc-*` files).
6. Extract the `.zip` to get the `.ipa`.

*Never enter your Apple ID or password on GitHub: the build does not need them.*


## Step 2: Install on your iPhone with `iloader` 2.4.8+

Use **[iloader 2.4.8 or newer](https://github.com/nab138/iloader)**, since that version fixes `-20970` on the installer side.

1. Run `iloader` on your computer (on Linux, e.g., `iloader-linux-amd64.AppImage`).
2. Confirm the version is **2.4.8+**.
3. Run **Reset Anisette State** if needed and sign in. If you get `-29004`, try **StikStore** and a hotspot.
4. Go to **Import IPA** and select the .ipa you downloaded or built.
5. When installation finishes, go to **Manage Pairing File** and assign your pairing file to **SideStore**.

---

## Step 3: Set up WireGuard with EMProxy (Local VPN)
In LiveContainer builds, do these steps in the SideStore inside LiveContainer.

SideStore needs a local VPN tunnel to communicate with its on-device helper. Modern builds use **EMProxy**, a built-in WireGuard server that runs locally on your iPhone. You do **not** need a remote VPN server or an external app; you only need the official WireGuard app to create the system tunnel that routes traffic to EMProxy.

### 3.1 Install WireGuard from the App Store

1. Open the **App Store** on your iPhone.
2. Search for **WireGuard** and install the official app by *WireGuard Development Team*.
3. Open WireGuard once to make sure it launches correctly.

### 3.2 Export the WireGuard configuration from SideStore

1. Open **SideStore** (the patched one you just installed).
2. Go to **Settings → User Customizations**.
3. Tap **Export WireGuard Config**.
4. A `.conf` file (usually named `SideStore.conf`) will be generated. Share it or save it to **Files** (for example, in *On My iPhone → SideStore*).
   - *Tip:* You can also tap the share sheet icon and choose **Copy to WireGuard** directly, if the option appears.

### 3.3 Import the configuration into WireGuard

1. Open the **WireGuard** app.
2. Tap the **`+`** button in the top right corner.
3. Select **Create from file or archive**.
4. Choose the `SideStore.conf` file you exported in the previous step.
5. Give the tunnel a name (e.g., `SideStore Local`) and tap **Save**.
6. Toggle the tunnel switch **ON**.
7. When iOS asks to add VPN configurations, tap **Allow** and authenticate with Face ID / Touch ID / passcode.

### 3.4 Enable the EMProxy server and start it

1. Go back to **SideStore → Settings → User Customizations**.
2. Toggle **EMProxy (WireGuard) Server** to **ON**.
3. Force-close SideStore from the app switcher.
4. Reopen SideStore.
5. Go to **Settings → Developer Options** and tap **Start EMProxy**.

### 3.5 Verify the local tunnel

1. Make sure the WireGuard app shows the tunnel as **Active** (the toggle is green).
2. Confirm the **VPN** icon appears in the status bar or Dynamic Island.
3. Keep WireGuard connected whenever you use SideStore to sign in, install apps, or refresh them.

> **Important:** This WireGuard tunnel is purely local (loopback). It does not route your internet traffic to a remote server. Do not modify the configuration or add a default route (`0.0.0.0/0`).

---

## Step 4: iPhone Configuration (prevent 503)

Open **SideStore** from your home screen.

### 4.1 Anisette and User Customizations

1. **Settings → User Customizations:**
   - **On-Device Anisette:** `OFF`
2. **Settings → Anisette Servers:**
   - Server: **SideStore (New)** (`https://new.ani.sidestore.io/`)
   - If it still fails, try **jkcoxson** (`https://mac-ani.jkcoxson.com/`).
   - **Auto Rotation:** `OFF`
3. **Reset `adi.pb` on user customizations:**
   - Do this with **Keep Headers** enabled. *(If you uncheck "Keep Headers", your custom Client-Info will be lost).*

### 4.2 SideSign Config (Raw JSON) — **Critical Step**

The default JSON with `OS X 26.6` triggers **503 "bad response from the server"**. this configuration below worked for me:

1. In SideStore: **Settings → User Customizations → SideSign Config**.
2. Select the **Raw JSON** tab.
3. Replace the entire content with this JSON:

```json
{
  "appleAuth" : {
    "appIDKey" : "ba2ec180e6ca6e6c6a542255453b24d6e6e5b2be0cc48bc1b0d8ad64cfe0228f",
    "userAgent" : "AuthKit/1 (Macintosh; OS X 10.15.7; 19H15)"
  },
  "developerServices" : {
    "clientID" : "XABBG36SBA",
    "protocolVersion" : "QH65B2",
    "servicesProtocolVersion" : "v1",
    "userAgent" : "Xcode"
  },
  "grandSlam" : {
    "authApp" : "com.apple.gs.xcode.auth",
    "clientAppName" : "Xcode",
    "clientBundleID" : "com.apple.dt.Xcode",
    "headerVersion" : "1.0.1",
    "service" : "iCloud",
    "userAgent" : "AuthKit/1 (Macintosh; OS X 10.15.7; 19H15) (com.apple.dt.Xcode/12.0)"
  }
}
```

4. Tap **Save Raw JSON**.
5. Run **Reset `adi.pb`** again with **Keep Headers** enabled so Anisette uses the new headers.
6. Force-close SideStore from the app switcher.
7. Make sure the **WireGuard** tunnel is still **ON** (Step 3.5).
8. Open SideStore and attempt **Sign in once**.
9. Keep the screen on: identity retries may take several minutes. **Do not tap the login button repeatedly.**

---

## Step 5: After signing in

- Go to **My Apps** → **Refresh All** to verify refresh works.
- Enable background refresh if available.
- In **SideSign Config**, tap **Export Config JSON** and save a backup copy.

---

## Credits & References

- [SideStore/SideStore](https://github.com/SideStore/SideStore)
- [SideStore/SideSign PR #14 (olivame)](https://github.com/SideStore/SideSign/pull/14) — Xcode headers and `-20970` fix
- [Project516](https://github.com/Project516) — new identity retry strategy (`-29004`)
- [WireGuard on the App Store](https://apps.apple.com/app/wireguard/id1441195209)
- [LiveContainer](https://github.com/LiveContainer/LiveContainer): the app bundled in the LiveContainer builds
- [BariStore](https://github.com/barismd/BariStore): sign-in fix used by LiveContainer's nightly SideStore
- Build workflows: `.github/workflows/compilar.yml` and `variantes.yml`

---

Extra note: Each time you refresh your apps make sure the EMProxy is running on Developer Options → Start EMProxy
