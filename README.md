# Everlights v3 for Home Assistant

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/everlights-dark.png">
    <img src="assets/everlights-light.png" alt="Everlights v3" width="300">
  </picture>
</p>

Home Assistant integration for Everlights v3 permanent holiday lights.

> [!WARNING]
> **Local control no longer works on bridge firmware B5010 (released 2026-10-30).** Everlights removed the local API on purpose and moved control to their cloud; they have confirmed this to users (see [issue #4](https://github.com/theOrakle/everlightsv3/issues/4)). On B5010 every control endpoint (`/v1/zones`, `/v1/sequences`, ...) returns `410 Gone` with `{"cloud": true}`, so this integration can no longer set colours or effects. From 1.4.1 it still loads on these bridges using the read-only status page (`GET /v1`): the signal and timestamp sensors keep working, the light shows as unavailable, and a repair notice explains why. New setups on a B5010 bridge are refused. Bridges often update themselves, so check yours in the Everlights app. There is no known way to downgrade. Local control will return only if Everlights restores it; if you want it back, please ask [Everlights support](https://myeverlights.com/contact-support/). Cloud support is not planned here. A separate, community-maintained cloud integration exists ([borski/everlightsv3_cloud](https://github.com/borski/everlightsv3_cloud)); it signs in with your Everlights account, and I have not reviewed its code, so check it yourself before using it.

It talks to your Everlights bridge on the local network (no cloud). This only works with bridge firmware older than B5010 (see the notice above). Each zone becomes a device with a light entity (colour and effect control) and diagnostic sensors for signal strength and the last request and response timestamps. The bridge is polled every 30 seconds.

> [!NOTE]
> This integration uses the `everlights` domain, which Home Assistant also uses for its built-in Everlights integration. Installing this one replaces the built-in one, so Home Assistant asks you to confirm. Do not use this if you use the built-in Everlights integration.

<!-- ha-marketplace:exclude-start -->
# Installation

[![Open your Home Assistant instance and open a repository in the Marketplace.](https://my.home-assistant.io/badges/marketplace_repository.svg)](https://my.home-assistant.io/redirect/marketplace_repository/?owner=theOrakle&repository=everlightsv3&category=integration)

The button above opens this repository in your Home Assistant. On Home Assistant 2026.10 or older it opens HACS instead, if you have it installed.

## Marketplace (Home Assistant 2026.11 and newer)

Home Assistant 2026.11 replaced HACS with the built-in Marketplace. This integration is not in the Marketplace catalog, so you add it from its GitHub link first.

1. Go to **Settings** → **Marketplace**. The first time, accept the community-content warning (**I understand the risks and agree** → **Continue**).
2. Select **Add from link** in the upper-right corner.
3. Enter `theOrakle/everlightsv3` under **GitHub link** and select **Add**. If you haven't connected GitHub yet, Home Assistant asks you to connect it first.
4. Open **Everlights v3** and select **Install**.
5. Check the version and select **Install** again. Tick **I understand this replaces the built-in integration** when asked (see the note above).
6. Select **Restart Home Assistant**, then continue with [Configuration](#configuration).

Already installed through HACS? You don't need to do anything. Home Assistant moved it to the Marketplace when you updated to 2026.11, and it keeps receiving updates.

<details>
<summary>HACS (Home Assistant 2026.10 and older)</summary>

1. Open **HACS**.
2. Click the three-dot menu (⋮) in the top right corner and select **Custom repositories**.
3. Enter `https://github.com/theOrakle/everlightsv3` under _Add custom repository URL_, select **Integration** as the _Type_, and click **Add**.
4. Close the _Custom repositories_ window.
5. Search for **Everlights v3**, open it, and click **Download**.
6. Restart Home Assistant, then continue with [Configuration](#configuration).

</details>

## Manual installation

1. Download or clone this repository.
2. Copy the **custom_components/everlights** folder into the **custom_components** folder of your Home Assistant configuration directory.
   - An easy way to do this is using the [Samba add-on](https://www.home-assistant.io/getting-started/configuration/#editing-configuration-via-sambawindows-networking), but feel free to do so however you want.
3. Restart Home Assistant, then continue with [Configuration](#configuration).

A manual install doesn't tell you when a new version is out, and you repeat these steps for every update. Installing through the Marketplace gives you an update entity, so new versions show up under **Settings** → **Updates**.
<!-- ha-marketplace:exclude-end -->

# Configuration

[![Open your Home Assistant instance and start setting up a new integration.](https://my.home-assistant.io/badges/config_flow_start.svg)](https://my.home-assistant.io/redirect/config_flow_start/?domain=everlights)

There is a config flow for this integration. After installing the custom component:

1. Go to **Settings** → **Devices & services**
2. Click **+ Add integration** (bottom right) to set up a new integration
3. Search for **Everlights v3** and click on it
4. You will be guided through the rest of the setup process via the config flow

# Development Releases

If you are developing locally and publishing through GitHub Releases:

1. Finalize code changes.
2. Run `./scripts/release.sh [patch|minor|major] ["commit message"]`.
3. If push fails due network/session issues, run `./scripts/push-release.sh [tag]`.
4. Create the GitHub Release from the pushed tag.

# Updating

New versions show up under **Settings** → **Updates**. Install the update and restart Home Assistant.

# Actions

This integration does not provide any actions. Control devices through the entities it creates (for example with the standard `switch`, `light`, `select` or `climate` actions).

# Removing the integration

1. Go to **Settings** → **Devices & services**, open **Everlights v3**, click the three-dot menu (⋮) next to the entry and choose **Delete**. The Everlights bridge entry, its devices and its entities are removed.
2. Remove the integration's files:
   - **Marketplace:** Home Assistant asks _Also uninstall Everlights v3?_ right after the delete. Select **Uninstall**. If you chose **Keep**, go to **Settings** → **Marketplace**, open **Everlights v3**, click the three-dot menu (⋮) and choose **Uninstall**.
   - **HACS (Home Assistant 2026.10 and older):** open **HACS**, find **Everlights v3**, click the three-dot menu (⋮) and choose **Remove**.
   - **Manual install:** delete the **custom_components/everlights** folder.
3. Restart Home Assistant.

---
