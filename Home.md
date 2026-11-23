View your Hubble camera in Home Assistant and, on supported models, read the temperature or adjust the camera from the same device page. This independent integration is in beta. Start with the model number on your camera or in its app.

The original examples use [revision ec125cd](https://github.com/jingle-jew/hubble-connected-home-assistant/commit/ec125cd2e261159bf625c89bb5fd526e97c337da). The HubbleClub 7101 guide also covers automatic discovery from subscriptions and live video verified on firmware `03.60.32`. [7101 hardware report](https://github.com/jingle-jew/hubble-connected-home-assistant/issues/4#issuecomment-7111737685)

## Set up a camera

1. Find your model in [Devices and features](https://github.com/jingle-jew/hubble-connected-home-assistant/wiki/Devices-and-features). The table tells you which sign-in to choose and which entities to expect.
2. Follow [Installation and configuration](https://github.com/jingle-jew/hubble-connected-home-assistant/wiki/Installation-and-configuration) to install the integration and add your first device.
3. For a Motorola VM85CONNECT, use the [manual setup guide](https://github.com/jingle-jew/hubble-connected-home-assistant/wiki/Motorola-VM85CONNECT-setup) when you reach the provider menu.

## Find out why something is missing

Open [Troubleshooting and diagnostics](https://github.com/jingle-jew/hubble-connected-home-assistant/wiki/Troubleshooting-and-diagnostics) if sign-in fails, a device is missing or video stays blank. The [FAQ](https://github.com/jingle-jew/hubble-connected-home-assistant/wiki/FAQ) covers offline use, unsupported sign-in methods and known model limits.

## Understand or contribute

Start with the diagrams in [Connections and protocols](https://github.com/jingle-jew/hubble-connected-home-assistant/wiki/Connections-and-protocols). Follow either half of a camera connection in [Cloud authentication and discovery](https://github.com/jingle-jew/hubble-connected-home-assistant/wiki/Cloud-authentication-and-discovery) and [Local video and camera controls](https://github.com/jingle-jew/hubble-connected-home-assistant/wiki/Local-video-and-camera-controls). [Architecture](https://github.com/jingle-jew/hubble-connected-home-assistant/wiki/Architecture) follows the same paths through the Python modules. [Development and contributing](https://github.com/jingle-jew/hubble-connected-home-assistant/wiki/Development-and-contributing) explains how to run the checks and document a new observation.

[Project and licence](https://github.com/jingle-jew/hubble-connected-home-assistant) · [Release notes](https://github.com/jingle-jew/hubble-connected-home-assistant/releases) · [Report a problem](https://github.com/jingle-jew/hubble-connected-home-assistant/issues/new/choose)
