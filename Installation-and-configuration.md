## Before you start

Use Home Assistant 2026.8 or later. Connect Home Assistant and the camera to the same trusted local network. Check the [model table](https://github.com/jingle-jew/hubble-connected-home-assistant/wiki/Devices-and-features) to see whether you need a Hubble account with a password, the Motorola manual setup, or just the address of a compatible local camera. If your model uses an account, first confirm that your camera appears in its official app.

## Install the integration

Installation gives Home Assistant the software. You will add the camera in the next section. Choose one installation method.

### Home Assistant Marketplace (2026.11 and later)

1. Open **Settings → Marketplace → Add from link**.
2. Paste `https://github.com/jingle-jew/hubble-connected-home-assistant`. Connect GitHub if asked and choose **Integration** if a type is requested.
3. Open **Hubble Connected**. Enable **Pre-release** in the repository settings to see beta versions. Select **Install** and follow the restart prompt.

### HACS on earlier supported versions

1. Open **HACS** from the Home Assistant sidebar. From the three-dot menu, choose **Custom repositories**.
2. Enter the repository address above, select **Integration** and choose **Add**.
3. Open **Hubble Connected** in HACS, choose **Download** and select the desired beta version. Enable pre-release versions if needed.
4. Restart Home Assistant. [HACS custom repositories](https://www.hacs.xyz/docs/faq/custom_repositories/)

### Manual installation

1. Download the **Source code (zip)** for your chosen [release](https://github.com/jingle-jew/hubble-connected-home-assistant/releases) and extract it on your computer.
2. Open the folder that holds your Home Assistant configuration, alongside `configuration.yaml`. Create `custom_components` there if needed.
3. From the extracted archive, copy the **hubble_connected** folder inside **custom_components** into that directory. Check that the result is `custom_components/hubble_connected/manifest.json`.
4. Restart Home Assistant. Leave the extracted repository's other folders on your computer.

## Add your camera

1. Open **Settings → Devices & services → Add integration** and search for **Hubble Connected**.
2. Choose **Hubble Connected/HubbleClub for Partners** for account discovery or a compatible local camera. Give the entry a name. For cloud discovery, enter the email and password you use in the official app. The integration selects the partner sign-in profile when needed.
3. For local-only setup with a compatible legacy model, leave both account fields empty. In **Local cameras**, you can enter a name followed by the camera address from your router, for example `Nursery=192.168.1.50`. Separate multiple entries with commas. If discovery already finds your cameras, leave this list empty.
4. For each detected 3667, you can leave **Local IP address** empty for automatic matching or enter that camera's private address to link its video and controls.
5. Submit the form. On the integration page, open the device and try its camera entity. See the [model table](https://github.com/jingle-jew/hubble-connected-home-assistant/wiki/Devices-and-features) before looking for additional controls.

For a HubbleClub 7101, use a version that includes the [7101 discovery fix](https://github.com/jingle-jew/hubble-connected-home-assistant/pull/7). Sign in at step 2 and leave the optional registration ID blank. Keep the camera and Home Assistant on the same LAN for live video.

For a VM85CONNECT, choose **Motorola VM85CONNECT (manual)** at step 2 and use the [VM85 setup guide](https://github.com/jingle-jew/hubble-connected-home-assistant/wiki/Motorola-VM85CONNECT-setup). You can add separate manual entries for multiple VM85 cameras. There is one shared Hubble account entry.

## Change settings

Open **Settings → Devices & services → Hubble Connected**, then choose **Configure** on the entry. You can update the Hubble sign-in, local cameras and optional list of registration IDs. An ID is useful when a known camera is missing from your account inventory. Enter only IDs from your own account and separate them with commas. This lookup needs cloud credentials. It cannot establish whether a model supports video.

Leave a saved Hubble password blank to retain it. Clear a 3667 address to resume automatic matching. On the manual VM85 entry, leaving the IP, device password or RTSP sign-in fields blank retains their stored values. Saving the options reloads the entry, which can briefly interrupt a stream.

## Update or remove

- **Marketplace or HACS.** Check **Settings → Updates** or the repository in your installer. Read the release notes, install the update and follow the restart prompt. Keep pre-releases enabled for beta updates. [Marketplace updates](https://contributors.home-assistant.io/marketplace/guides/releases/)
- **Manual updates.** Back up your configuration. Replace the integration folder with the folder from the new release and restart Home Assistant.
- **Uninstall.** Under **Settings → Devices & services → Hubble Connected**, open each entry's three-dot menu and select **Delete**. Then remove the downloaded integration using the same installer. For a manual installation, remove only `custom_components/hubble_connected`. Restart Home Assistant.
- **Local data.** Cloud setup may have written `hubble_cloud_structure.json` next to `configuration.yaml`. Remove it if you also want to clear that file. Earlier backups can still contain saved credentials. Removing this integration leaves your camera registered with its vendor account.

[Help with sign-in, discovery or video](https://github.com/jingle-jew/hubble-connected-home-assistant/wiki/Troubleshooting-and-diagnostics)
