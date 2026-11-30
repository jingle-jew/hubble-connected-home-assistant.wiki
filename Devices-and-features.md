An **entity** is an individual reading, control or camera view on a Home Assistant device page. Look for your exact model. A similar product name can use a different sign-in method or video service. The results below come from tests on owner-operated cameras and depend on the firmware.

| Camera | Setup and live view | Readings | Controls |
| --- | --- | --- | --- |
| 0667 (MBP667) | Hubble account or local setup. Direct local RTSP video. | Temperature, Wi-Fi strength and connectivity, current video bitrate | Night vision, video bitrate, indicator LED, ceiling mount |
| 1667 (MBP667) | Hubble account or local setup. Direct local RTSP video. | Same readings as 0667, plus current brightness and contrast | Same controls as 0667, plus brightness and contrast |
| 1844 (Luvion Essential Connect) | HubbleClub for Partners. Local Orbweb video with a shared go2rtc stream. | Unverified | Unverified |
| 3667 (MBP667) | Hubble account, optional local IP. Local Orbweb video (H.264). | Local temperature, Wi-Fi strength, bitrate and brightness. Cloud fallback can provide the first three. | Local night vision, bitrate, brightness and ceiling mount |
| 7101 (HubbleClub, firmware `03.60.32`) | Hubble account, automatic subscription lookup. Live video over Orbweb LAN. | Temperature, Wi-Fi strength and bitrate unavailable in the reported setup | No working controls reported |
| Motorola VM85CONNECT | Manual Motorola Nursery setup. Local Orbweb video (H.264) and G.711 A-law audio. | Camera entity only | Camera entity only |
| Motorola Focus71 | Hubble account | Unverified | Unverified |

[Compatibility record at the documented revision](https://github.com/jingle-jew/hubble-connected-home-assistant/blob/ec6cd1b0986c360042086cf98a8b1c8b418fa78b/COMPATIBLE_DEVICES.md) · [Luvion test report](https://github.com/jingle-jew/hubble-connected-home-assistant/pull/1) · [Motorola test report](https://github.com/jingle-jew/hubble-connected-home-assistant/pull/2)

## What to expect on the device page

A **sensor** displays a reading such as temperature or current bitrate. A **binary sensor** has two states, for example Wi-Fi connected or disconnected. A **select** offers verified choices for night vision or bitrate. A **number** adjusts image levels on supported models. A **switch** toggles a feature such as ceiling mount, which flips the picture for an upside-down camera.

The direct local models read sensors and accept controls over local HTTP. Cloud readings on the 0667, 1667 and 1844 remain unverified. A 3667 can have a working cloud temperature reading even when its local stream is unavailable. Its cloud fallback covers readings only. Home Assistant handles the displayed temperature unit. [How values reach the device page](https://github.com/jingle-jew/hubble-connected-home-assistant/wiki/Local-video-and-camera-controls)

## Model-specific limits

- **0667.** Changing brightness or contrast stopped the video encoder on tested firmware. Home Assistant suppresses those entities.
- **3667.** Its contrast request returned HTTP 204 (no content). Brightness is available. The supported bitrate choices are 100, 300, 600 and 1000 kbit/s. The indicator LED control is unverified for this model.
- **1844.** Multiple viewers, reopening and reconnection were tested using Home Assistant's shared stream. The partner sign-in profile is selected automatically.
- **7101.** GodofGTASA confirmed live video and a night-vision image. The cloud inventory returned no temperature or Wi-Fi strength. It listed brightness, contrast, pan and zoom, but those controls and night-vision switching still need testing. [7101 hardware report](https://github.com/jingle-jew/hubble-connected-home-assistant/issues/4#issuecomment-7111737685) · [Sensor and control tracking](https://github.com/jingle-jew/hubble-connected-home-assistant/issues/6)
- **VM85CONNECT.** The reported hardware and firmware were 1.2.03 and 1.6.45 respectively. See [manual setup](https://github.com/jingle-jew/hubble-connected-home-assistant/wiki/Motorola-VM85CONNECT-setup).
- **Other features.** Pan/tilt/zoom controls, two-way talk, motion events and vendor cloud snapshots are outside the current entity set. A still image produced from the live stream is a separate feature.

For another model or firmware, report which account app you used, which entities appeared and what worked on the physical camera. Review diagnostics before sharing. [Report a model](https://github.com/jingle-jew/hubble-connected-home-assistant/issues/new/choose) · [Diagnostics guide](https://github.com/jingle-jew/hubble-connected-home-assistant/wiki/Troubleshooting-and-diagnostics)
