# Building & Installing Retichat-ios (RNS 1.6.2 + LXMF 1.3.2) Without a Mac

This fork is pre-patched for `WickedBravus/Reticulum-rust` (`rns-1.6.2`) and `WickedBravus/LXMF-rust` (`lxmf-1.3.2`) and includes a ready-to-run GitHub Actions macOS workflow at `ci/build-ios-ipa.yml`.

## Step 1: Enable the GitHub Actions Workflow (One-Time, 15 Seconds in Browser)

GitHub blocks Personal Access Tokens without the `workflow` permission from writing directly to `.github/workflows/`, so the workflow file is stored at `ci/build-ios-ipa.yml`.

1. Open **https://github.com/WickedBravus/Retichat-ios/blob/main/ci/build-ios-ipa.yml**
2. Click the **Edit (pencil)** icon in the top right.
3. In the filename path box at the top, change `ci/build-ios-ipa.yml` to `.github/workflows/build-ios-ipa.yml`.
4. Click **Commit changes…** → **Commit changes**.

## Step 2: Build the `.ipa` on GitHub Actions (No Mac Required)

1. Open **https://github.com/WickedBravus/Retichat-ios/actions**
2. Select **Build Retichat iOS IPA (RNS 1.6.2 + LXMF 1.3.2)** in the left sidebar.
3. Click **Run workflow** (defaults already point to `rns-1.6.2` and `lxmf-1.3.2`).
4. Wait ~8–12 minutes (first build; ~3 minutes on cached rebuilds).
5. Download your `.ipa` from the **Artifacts** section at the bottom of the completed run:
   - **`Retichat-sideload-free-ipa`** → use with a **free Apple ID** (SideStore / Sideloadly). Strips `NotificationService.appex` so free Apple IDs do not fail on APNs push extensions or the 3-App-ID cap.
   - **`Retichat-full-unsigned-ipa`** → use with a **paid Apple Developer account ($99/yr)** or paid signing service (keeps `NotificationService.appex` + APNs support).

## Step 3: Prepare Your iPhone (iOS 17.6+)

1. Enable **Developer Mode**: *Settings → Privacy & Security → Developer Mode → On* (reboot when prompted).

## Step 4: Sideload onto Your iPhone (Windows or Linux)

### Option A: SideStore (Recommended for Free Apple ID — Auto-Refreshes Over Wi-Fi)
1. Install **SideStore** onto your iPhone once from Windows/Linux (follow https://sidestore.io/ — requires USB cable only for initial setup).
2. Download and unzip `Retichat-sideload-free-ipa.zip` on your iPhone (Files app) to get `Retichat-sideload-free.ipa`.
3. Open **SideStore → My Apps → `+`**, select `Retichat-sideload-free.ipa`, and install.
4. Trust your developer profile under *Settings → General → VPN & Device Management*.
5. SideStore refreshes the 7-day signature right on your iPhone over Wi-Fi — no PC needed after setup.

### Option B: Sideloadly (Windows — Quick USB Install)
1. Install **Sideloadly** (https://sideloadly.io/) and iTunes (non-Microsoft-Store version) on Windows.
2. Plug your iPhone in via USB and click **Trust** on the iPhone.
3. Drag `Retichat-sideload-free.ipa` into Sideloadly, enter your Apple ID, and click **Start**.
4. Trust your developer profile under *Settings → General → VPN & Device Management*.
5. Re-sign every 7 days (Sideloadly supports automatic Wi-Fi refresh when on the same LAN).

### Free Apple ID Notes
- Foreground/active TCP, UDP, AutoInterface, BLE, RNS 1.6.2 network stamps, LXMF 1.3.2 messaging, propagation sync, and ratchets all work normally.
- Apple does not allow APNs Push Notifications (`aps-environment`) or `NotificationService` push decryption extensions on free Apple IDs; for suspended push wakeups, use a paid Apple Developer account with `Retichat-full-unsigned.ipa`.
