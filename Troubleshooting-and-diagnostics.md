Start with the first step that fails. A sign-in error, an empty account inventory and a blank picture happen at different points. Record the Home Assistant version, integration version, exact camera model, firmware (if known) and the time of one attempt.

## Collect a short, useful log

1. Open **Settings → Devices & services → Hubble Connected**. Use the integration's three-dot menu to **Enable debug logging**.
2. Reproduce the problem once. For a video issue, open one live view and give the first connection time to complete.
3. Return to the integration, **Disable debug logging** and save the offered log. You can also inspect **Settings → System → Logs** and filter for `hubble_connected`.
4. From the entry menu choose **Download diagnostics**. If setup stopped before an entry was created, report the exact error shown on the form instead. [Home Assistant logging guide](https://www.home-assistant.io/docs/configuration/troubleshooting/) · [Download diagnostics](https://www.home-assistant.io/integrations/diagnostics/)

## Locate the failure

| What you see | What to check next |
| --- | --- |
| The form says the cloud rejected the credentials | Try the same sign-in in the official app. Check whether it expects a password or an email code. Partner profile fallback happens automatically on a rejected standard login, including HTTP 424 at that endpoint. [Email-code case](https://github.com/jingle-jew/hubble-connected-home-assistant/wiki/FAQ) |
| The form says it cannot connect | Check internet and DNS access from the Home Assistant host to the Hubble service. A timeout means no usable response arrived. Retyping a password does not test that route. |
| The cloud returned an unsupported response | The API answered, but the integration could not interpret it. Include the message and versions. Keep the actual account response private. |
| Sign-in succeeds but the camera is missing | Confirm that the owner's app lists it. Inspect the diagnostics inventory and route counts below. For a detected 3667, check its optional IP. A missing registration ID can be entered through Configure if you already know it. |
| Direct camera readings work but video stays blank | Compare your model with the tested direct-RTSP models. Verify that Home Assistant and the camera can reach each other on the same LAN. Sensor HTTP traffic and media use different paths. |
| An Orbweb camera is listed but cannot stream | Check local reachability and outbound rendezvous connectivity. Start with one viewer. A device can appear from account inventory before any media connection succeeds. |
| A specific control is missing | Check the model and firmware table. Contrast on the tested 3667 and image controls on the 0667 are intentionally suppressed. [Devices and features](https://github.com/jingle-jew/hubble-connected-home-assistant/wiki/Devices-and-features) |

These are examples of messages emitted by the code, with no user data. The exception name narrows the failed stage. It does not establish a hardware fault.

```text
Hubble cloud authentication unavailable; local entities remain active: HubbleCloudCannotConnect
Hubble subscription inventory unavailable: HubbleCloudProtocolError
Orbweb LAN stream is temporarily unavailable: TimeoutError
```

The first points to cloud connectivity during startup. The second means the subscription lookup did not return an expected response, while the primary inventory may still be usable. The third concerns opening the local media route. [Cloud messages](https://github.com/jingle-jew/hubble-connected-home-assistant/blob/ec125cd2e261159bf625c89bb5fd526e97c337da/custom_components/hubble_connected/cloud.py) · [Stream messages](https://github.com/jingle-jew/hubble-connected-home-assistant/blob/ec125cd2e261159bf625c89bb5fd526e97c337da/custom_components/hubble_connected/camera.py)

## Read the diagnostics

- **`cloud_inventory`** describes account records. `has_orbweb_credentials` records whether the necessary fields were present. A false `arp_match` alone cannot prove a camera is unreachable.
- **`backend`**, **`direct_rtsp_camera_count`** and **`orbweb_lan_camera_count`** describe available routes. `local_only` with both counts at zero means no video backend was set up. A positive count is still separate from successfully decoding a frame.
- **`local_cameras`**, **`cloud_command_cameras`** and **`orbweb_command_cameras`** distinguish the source of readings. A null value can mean one getter was unavailable. Check other measurements before concluding that the camera is offline.

Review the download before sharing. Integration diagnostics omit credentials, IP addresses, MAC addresses and camera names. The separate local file `hubble_cloud_structure.json` can contain names. Keep it, full logs, packet captures, RTSP URLs, screenshots of credentials and Home Assistant's `.storage` files private. Report a vulnerability using the private channel. [Diagnostics implementation](https://github.com/jingle-jew/hubble-connected-home-assistant/blob/ec125cd2e261159bf625c89bb5fd526e97c337da/custom_components/hubble_connected/diagnostics.py) · [Bug report](https://github.com/jingle-jew/hubble-connected-home-assistant/issues/new/choose) · [Security policy](https://github.com/jingle-jew/hubble-connected-home-assistant/blob/main/SECURITY.md)
