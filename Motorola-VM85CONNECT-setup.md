Use this path for a **Motorola VM85CONNECT** you can already view in the **Motorola Nursery** Android app. The reported test used hardware **1.2.03** with firmware **1.6.45**. It produced one camera entity with H.264 video and G.711 A-law audio. [Owner's test report](https://github.com/jingle-jew/hubble-connected-home-assistant/pull/2)

## Prepare the camera details

Keep the camera and Home Assistant on the same local network. Find its private IPv4 address in your router's list of connected devices. The setup form also needs the connection details for this specific camera from your authorised Motorola Nursery session. A temporary share code and your app login password serve different purposes and cannot fill those fields.

The published Windows PowerShell helper is provided with the project for initial owner setup. It requires a working Motorola Nursery session, a trusted Windows computer and Android Platform-Tools (ADB). Use a private terminal and follow the helper's prompts for one camera. If the app version doesn't supply the required details, leave setup incomplete. A phone is only needed for initial provisioning. [Published VM85 onboarding procedure](https://github.com/jingle-jew/hubble-connected-home-assistant/blob/ec125cd2e261159bf625c89bb5fd526e97c337da/README.md#motorola-vm85connect-manual) · [Android Platform-Tools](https://developer.android.com/tools/releases/platform-tools)

## Fill in Home Assistant

After [installing the integration](https://github.com/jingle-jew/hubble-connected-home-assistant/wiki/Installation-and-configuration), open **Settings → Devices & services → Add integration → Hubble Connected → Motorola VM85CONNECT (manual)**.

| Field | What to enter |
| --- | --- |
| Camera name | A name you will recognise on the device page. |
| Camera LAN IP address | The camera's private IPv4 address from your router. |
| Orbweb SID | The device-specific identifier for the selected camera. |
| Orbweb account and device password | The credentials for its Orbweb connection. |
| RTSP username and password | The separate credentials for its media stream. |

Submit the form, open the new device and start live view. Allow time for the first frame while the local session is established. Several viewers connecting during startup can delay it. If the address changes, update it with **Configure** on this camera's entry.

## Keep the details private

Home Assistant stores the connection details so it can reopen the session after a restart. Protect your configuration and backups. The helper output and optional clipboard copy contain camera credentials. Keep them out of shared terminals, screenshots, logs and issues. Disable USB debugging when you finish using it.

Automatic Motorola/5GenCare sign-in and email codes are outside this setup flow. The VM65X Connect report concerns a different app. [FAQ](https://github.com/jingle-jew/hubble-connected-home-assistant/wiki/FAQ) · [Troubleshooting](https://github.com/jingle-jew/hubble-connected-home-assistant/wiki/Troubleshooting-and-diagnostics)
