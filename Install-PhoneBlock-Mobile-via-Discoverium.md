# Install PhoneBlock Mobile via Discoverium / Obtainium

This guide shows how to install and update **PhoneBlock Mobile** directly from its GitHub source using [Discoverium](https://github.com/cygnusx-1-org/Discoverium) (a fork of [Obtainium](https://github.com/ImranR98/Obtainium)).

## Why Discoverium instead of Google Play or F-Droid?

- **Smaller footprint** than the F-Droid store
- **No additional app verification** delays
- **Immediate updates** as soon as they are published on GitHub (e.g., emergency fixes)

> **Note:** This guide uses Discoverium, but the same steps work with Obtainium as well.

## Prerequisites

- An Android device
- A web browser on that device

## Step 1 — Install Discoverium

Go to the [Discoverium releases page](https://github.com/cygnusx-1-org/Discoverium/releases) and download the latest `.apk` file listed under **Assets**.

![Download the latest APK from the Assets section](https://raw.githubusercontent.com/wiki/haumacher/phoneblock/images/discoverium-example.png)

Install the APK on your device. You may need to allow installation from unknown sources.

## Step 2 — Launch Discoverium

Open Discoverium and make sure it is running. It should look like this:

<img src="https://raw.githubusercontent.com/wiki/haumacher/phoneblock/images/discoverium-step1.png" alt="Discoverium app list showing only Discoverium itself" width="300">

## Step 3 — Import PhoneBlock Mobile

Click one of the links below **on your Android device** to import PhoneBlock Mobile into Discoverium:

- [**PhoneBlock Mobile** (English description)](https://apps.obtainium.imranr.dev/redirect.html?r=obtainium://app/%7B%22id%22%3A%22de.haumacher.phoneblock_mobile%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2Fhaumacher%2Fphoneblock%22%2C%22author%22%3A%22haumacher%22%2C%22name%22%3A%22PhoneBlock%20Mobile%22%2C%22installedVersion%22%3A%22%22%2C%22latestVersion%22%3A%22%22%2C%22preferredApkIndex%22%3A0%2C%22additionalSettings%22%3A%22%7B%5C%22includePrereleases%5C%22%3Atrue%2C%5C%22fallbackToOlderReleases%5C%22%3Atrue%2C%5C%22about%5C%22%3A%5C%22The%20spam%20filter%20for%20your%20phone%20(FRITZ!Box%20or%20mobile)%20%E2%80%93%20no%20costs%2C%20no%20additional%20hardware.%5C%22%7D%22%2C%22lastUpdateCheck%22%3A0%2C%22pinned%22%3Afalse%2C%22categories%22%3A%5B%5D%2C%22releaseDate%22%3A0%2C%22overrideSource%22%3Anull%2C%22allowIdChange%22%3Afalse%7D)
- [**PhoneBlock Mobile** (German description)](https://apps.obtainium.imranr.dev/redirect.html?r=obtainium://app/%7B%22id%22%3A%22de.haumacher.phoneblock_mobile%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2Fhaumacher%2Fphoneblock%22%2C%22author%22%3A%22haumacher%22%2C%22name%22%3A%22PhoneBlock%20Mobile%22%2C%22installedVersion%22%3A%22%22%2C%22latestVersion%22%3A%22%22%2C%22preferredApkIndex%22%3A0%2C%22additionalSettings%22%3A%22%7B%5C%22includePrereleases%5C%22%3Atrue%2C%5C%22fallbackToOlderReleases%5C%22%3Atrue%2C%5C%22about%5C%22%3A%5C%22Der%20Spam-Filter%20f%C3%BCr%20dein%20Telefon%20(FRITZ!Box%20oder%20Mobil)%20%E2%80%93%20keine%20Kosten%2C%20keine%20Zusatzhardware.%5C%22%7D%22%2C%22lastUpdateCheck%22%3A0%2C%22pinned%22%3Afalse%2C%22categories%22%3A%5B%5D%2C%22releaseDate%22%3A0%2C%22overrideSource%22%3Anull%2C%22allowIdChange%22%3Afalse%7D)

> **Note:** These links open a redirect page that launches Discoverium (or Obtainium) on your Android device. The app must be installed for the redirect to work.

## Step 4 — Confirm the import

On the next screen, keep the default import format (**Raw JSON**) and tap **Continue**.

<img src="https://raw.githubusercontent.com/wiki/haumacher/phoneblock/images/discoverium-step2.png" alt="Import App dialog showing Raw JSON format" width="300">

PhoneBlock Mobile should now appear in your app list:

<img src="https://raw.githubusercontent.com/wiki/haumacher/phoneblock/images/discoverium-step3.png" alt="App list showing Discoverium and PhoneBlock Mobile" width="300">

## Step 5 — Open the PhoneBlock Mobile entry

Tap on **PhoneBlock Mobile** in Discoverium to open the app details page.

<img src="https://raw.githubusercontent.com/wiki/haumacher/phoneblock/images/discoverium-step4.png" alt="PhoneBlock Mobile entry showing Not installed" width="300">

## Step 6 — Install PhoneBlock Mobile

Tap the **Install** button at the bottom of the app details page.

<img src="https://raw.githubusercontent.com/wiki/haumacher/phoneblock/images/discoverium-step5.png" alt="App details page with Install button" width="300">

Confirm by tapping **Install** on the system dialog.

<img src="https://raw.githubusercontent.com/wiki/haumacher/phoneblock/images/discoverium-step6.png" alt="System install confirmation dialog" width="300">

<img src="https://raw.githubusercontent.com/wiki/haumacher/phoneblock/images/discoverium-step7.png" alt="Installation in progress" width="300">

## Step 7 — Set PhoneBlock Mobile as default Caller ID app

Open **Android Settings > Default apps** and set PhoneBlock Mobile as your **Default Caller ID & spam app** by selecting its radio button.

<img src="https://raw.githubusercontent.com/wiki/haumacher/phoneblock/images/discoverium-step8.png" alt="Android Default apps settings showing PhoneBlock Mobile selected" width="300">

## Done!

You will now always receive the newest version of PhoneBlock Mobile immediately after it is published on GitHub. Discoverium will notify you when updates are available.

You can use the same process to add other apps from GitHub as well.

---

*This guide was contributed by [@MarkyMarkDE](https://github.com/MarkyMarkDE) in [issue #272](https://github.com/haumacher/phoneblock/issues/272).*
