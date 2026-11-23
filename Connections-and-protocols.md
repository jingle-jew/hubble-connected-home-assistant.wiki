A camera can use the internet to establish a connection and still send its video entirely over your home network. To understand your setup, follow three things separately: how Home Assistant finds the device, how it opens the stream, and where it reads measurements.

## A camera with direct local video

On the tested 0667 and 1667, Home Assistant can find a camera already visible on its local network or use the address you supply. It asks whether the camera speaks RTSP, the protocol that sets up a live media session. The integration requests UDP transport for the media. A separate HTTP exchange reads temperature or changes a verified setting. Both exchanges can work with no Hubble account.

```mermaid
flowchart LR
    HA["Home Assistant"] -->|RTSP session request| Cam["Legacy camera"]
    Cam -->|Media over UDP| HA
    HA -->|HTTP request| Cam
    Cam -->|Reading or acknowledgement| HA
```

A working temperature sensor confirms the HTTP path. To check the media path, open live view and wait for a picture. [Local video and camera controls](https://github.com/jingle-jew/hubble-connected-home-assistant/wiki/Local-video-and-camera-controls)

## A 3667 with account-assisted local video

1. Home Assistant signs in to Hubble over HTTPS and requests the camera inventory. This can supply the device-specific ownership credentials.
2. An Orbweb **rendezvous** service helps the two endpoints find one another. Home Assistant contacts the discovery service over HTTPS, then exchanges connection information with a returned server over TCP.
3. The camera and Home Assistant establish an encrypted local TCP tunnel. Inside that connection, Home Assistant authenticates to the camera and carries its RTSP session. The 3667 also accepts its verified HTTP readings and controls inside the tunnel.

```mermaid
flowchart LR
    HA["Home Assistant"] -->|Sign in and read inventory| Hubble["Hubble cloud"]
    HA <-->|Session setup| Rendezvous["Orbweb rendezvous"]
    Cam["3667 camera"] <-->|Local tunnel for RTSP and HTTP| HA
```

The internet service is involved each time a new mapping needs to be established. Failure there can prevent a new stream even when both devices are online at home. Internet relay fallback is disabled. A manual VM85 entry supplies its camera credentials during setup and still needs rendezvous. [Cloud authentication and discovery](https://github.com/jingle-jew/hubble-connected-home-assistant/wiki/Cloud-authentication-and-discovery)

## What leaves your home?

Hubble receives the sign-in and inventory requests for cloud accounts. The Orbweb service receives session setup traffic. For eligible cameras without a local command binding, some measurements can travel through Hubble's cloud command service. Normal video follows the local paths shown above. Direct local HTTP and RTSP have no built-in transport encryption in this implementation, so use a trusted network. The project maintainer receives no camera data or analytics from the integration.

A persistent stream can carry data continuously without WebSocket. This integration opens RTSP and Orbweb connections for media, and its coordinators poll for sensor values. The implementation includes isolated tests for other Orbweb modes. They do not enable off-LAN viewing. [Runtime setup](https://github.com/jingle-jew/hubble-connected-home-assistant/blob/ec125cd2e261159bf625c89bb5fd526e97c337da/custom_components/hubble_connected/__init__.py) · [Orbweb LAN client](https://github.com/jingle-jew/hubble-connected-home-assistant/blob/ec125cd2e261159bf625c89bb5fd526e97c337da/custom_components/hubble_connected/orbweb/lan_client.py) · [Security policy](https://github.com/jingle-jew/hubble-connected-home-assistant/blob/main/SECURITY.md)
