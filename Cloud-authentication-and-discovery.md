## One sign-in, several requests

HTTP is a request and response protocol. A client names a resource, sends a method such as GET (read) or POST (submit), and receives a status and a response body. HTTPS protects this exchange with TLS while it travels to the service. Hubble's web API exposes resources such as lists of cameras and returns structured JSON data. This is how Home Assistant can discover a camera without knowing its changing local IP address. [HTTP semantics](https://www.rfc-editor.org/rfc/rfc9110) · [TLS overview](https://www.rfc-editor.org/rfc/rfc8446)

Home Assistant sends the owner's login over HTTPS to `api.hubble.in`. It tries the standard Hubble profile first. If that profile is rejected, including HTTP 401, 403 or 424 at the login endpoint, it tries the partner profile. For example, a Luvion 1844 may succeed on this second attempt. A timeout has a different meaning and is handled as a connection error.

A successful response supplies a token, a temporary credential used with the selected profile for later API calls. Home Assistant keeps the configured login so it can authenticate again when the entry is set up or reloaded. The cloud client has no periodic refresh-token exchange. Renewal of an Orbweb video tunnel is a separate operation. Protect configuration backups and keep complete request URLs out of reports, as API requests can include a token. [Cloud client and error handling](https://github.com/jingle-jew/hubble-connected-home-assistant/blob/ec125cd2e261159bf625c89bb5fd526e97c337da/custom_components/hubble_connected/cloud.py)

## Find the account record

The owned-device inventory can include the model, status, network identity and Orbweb connection details. A record establishes that the API returned a device for this account. Live video still requires a working media route.

A 3667 or 7101 can appear in the account’s subscription list even when the owned-device list is empty. Home Assistant uses the registration ID from the subscription to request the individual camera profile and checks that the returned identity matches. You can leave the optional registration ID field blank for this lookup. On the tested 7101, the profile supplied the Orbweb credentials used for live video on the same LAN. [Inventory tests](https://github.com/jingle-jew/hubble-connected-home-assistant/blob/ec94c49dd5df6251485dee456d49a83a47421e77/tests/test_cloud.py) · [7101 hardware report](https://github.com/jingle-jew/hubble-connected-home-assistant/issues/4#issuecomment-7111737685)

## Match the record to a local address

A router can assign a different **IP address** when a camera reconnects. A **MAC address** identifies a network interface on the local link. IPv4 neighbours learn this association through the Address Resolution Protocol (ARP). Home Assistant's host may already have a cache of recent associations. The integration reads complete private-address entries from the Linux neighbour table at `/proc/net/arp`. This avoids scanning every address on the network. [ARP specification](https://www.rfc-editor.org/rfc/rfc826) · [Discovery code](https://github.com/jingle-jew/hubble-connected-home-assistant/blob/ec125cd2e261159bf625c89bb5fd526e97c337da/custom_components/hubble_connected/discovery.py)

For an owned camera, an exact MAC match links the cloud record to its local address, even if its direct HTTP service is unavailable. For an unknown cached neighbour, a read-only camera response must confirm the same MAC. An empty cache, a different network segment or an unavailable getter can leave an otherwise powered camera undiscovered.

For example, if a detected 3667 lacks video, enter its private address in that camera's optional setup screen. This explicitly associates the local route with the cloud identity. You can clear the address later to resume automatic matching. On a compatible direct-RTSP camera, a named local address lets you start without a cloud login. [Installation and configuration](https://github.com/jingle-jew/hubble-connected-home-assistant/wiki/Installation-and-configuration)

## When a reading uses the cloud

If an eligible camera has no Orbweb command binding, the coordinator can request temperature, Wi-Fi strength and bitrate as cloud jobs. It submits a getter and checks the job for a result at two-second intervals, up to ten checks per getter. A malformed value or timeout may leave one reading unavailable. The checks add network round trips and require the vendor service. A working local binding on a 3667 takes the local path. Failure of an individual local read does not automatically switch that request to the cloud. [Coordinator](https://github.com/jingle-jew/hubble-connected-home-assistant/blob/ec125cd2e261159bf625c89bb5fd526e97c337da/custom_components/hubble_connected/coordinator.py) · [Connection diagrams](https://github.com/jingle-jew/hubble-connected-home-assistant/wiki/Connections-and-protocols)
