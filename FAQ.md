## Can I use a camera without internet access?

On tested 0667 and 1667 cameras, local-only setup can provide direct video, readings and controls. Account discovery needs internet. Orbweb cameras carry media locally but need internet rendezvous to establish a session, including when a tunnel must be reopened. [Connection diagrams](https://github.com/jingle-jew/hubble-connected-home-assistant/wiki/Connections-and-protocols)

## Do I need to leave my phone running?

The phone is only used for initial provisioning on the manual VM85 path. Once the integration has the camera details, Home Assistant opens the stream itself. Removing the mobile app is different from removing a camera from its owner account. Unlinking a camera can break account-assisted setup or later connections. [VM85 setup](https://github.com/jingle-jew/hubble-connected-home-assistant/wiki/Motorola-VM85CONNECT-setup)

## My app signs in with an email code. What should I enter?

The Hubble form supports email and password. The VM65X Connect report describes a different app that requires a one-time email code. The current integration has no input or exchange for this code. The manual VM85 procedure has been verified for a different model and app. A working VM65X route remains unconfirmed. [Issue 3](https://github.com/jingle-jew/hubble-connected-home-assistant/issues/3)

## My 7101 appears in HubbleClub. Why is it missing here?

Use an integration version that includes the [7101 discovery fix](https://github.com/jingle-jew/hubble-connected-home-assistant/pull/7). Sign in with the Hubble account used in the app, leave the optional registration ID blank and reload the entry if it was already configured. Home Assistant checks subscriptions even when the owned-device list is empty. On firmware `03.60.32`, this created a camera entity and live video worked over Orbweb on the same LAN. If the camera is still missing, check the subscription and discovery counts in the debug log. [7101 hardware report](https://github.com/jingle-jew/hubble-connected-home-assistant/issues/4#issuecomment-7111737685) · [Troubleshooting](https://github.com/jingle-jew/hubble-connected-home-assistant/wiki/Troubleshooting-and-diagnostics)

## Does HTTP 424 mean my partner account is unusable?

On the login endpoint it triggers a second attempt using the Hubble partner profile. Give the form time to finish. If both attempts fail, verify the account in its official app and record the final error shown in Home Assistant. [Sign-in behaviour](https://github.com/jingle-jew/hubble-connected-home-assistant/wiki/Cloud-authentication-and-discovery)

## I have temperature but no picture. Is the camera offline?

A 3667 may obtain a temperature reading from a cloud job while local video is unavailable. A legacy camera may answer an HTTP getter while its media service fails. Check the video counts and open a live view to test media separately. [Interpret the diagnostics](https://github.com/jingle-jew/hubble-connected-home-assistant/wiki/Troubleshooting-and-diagnostics)

## Why is a feature from the mobile app missing?

Entities follow tested camera behaviour. For example, the 0667 hides brightness and contrast because changing them stopped video on tested firmware. The VM85 exposes a camera entity only. Home Assistant handles temperature display units. Pan/tilt/zoom, talkback, motion events and vendor cloud snapshots are outside this integration's current feature set. [Model-by-model coverage](https://github.com/jingle-jew/hubble-connected-home-assistant/wiki/Devices-and-features)

## What should I include in a compatibility report?

Give the model, firmware, app and sign-in method, both software versions and which actions actually worked. A picture from live view, a changing temperature and a setting that reads back are three different observations. Describe the result in words and attach reviewed, redacted diagnostics if available. [Report a camera](https://github.com/jingle-jew/hubble-connected-home-assistant/issues/new/choose)
