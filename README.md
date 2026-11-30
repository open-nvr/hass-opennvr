# OpenNVR for Home Assistant

A Home Assistant custom integration for [OpenNVR](https://github.com/open-nvr/open-nvr). It covers live cameras, detections, alerts, controls, recordings and notifications, and needs no MQTT.

**Full documentation:** [docs/index.md](https://github.com/open-nvr/hass-opennvr/blob/main/docs/index.md) covers token scopes, entities, actions, Assist, the media browser, troubleshooting and removal.

## Installation
1. In Home Assistant, open **HACS**, search for **OpenNVR** and download it.
2. Restart Home Assistant.

To install by hand instead, copy `custom_components/opennvr` into your Home Assistant `config/custom_components` folder and restart Home Assistant.

## Setup
1. In OpenNVR, open **Settings > API Tokens** and create a token with the Home Assistant preset. The secret is shown once.
2. In Home Assistant, add the **OpenNVR** integration. Enter OpenNVR's address (for example `https://192.168.1.20`) and the token. Turn off certificate verification if the server uses OpenNVR's default self-signed certificate. Servers running the optional mDNS announcer are offered automatically; you still enter a token.
3. Choose the cameras. If you leave all of them selected, cameras you add to OpenNVR later appear too.

The token needs `settings.view` and `cameras.view`. Without `live.view`, `recordings.view` or `alerts.view`, the features that need them stay unavailable, and the setup step names what is missing.

If the token is revoked or expires, Home Assistant asks for a new one (reauthentication). If the server moves, use **Reconfigure**. The **Options** change the cameras and how long notification links stay valid.

## Notifications
The integration fires two Home Assistant events for automations:
- `opennvr_alert` when an OpenNVR alert lands: severity, title, app, camera entity, and `image_url`.
- `opennvr_media_ready` when an alert's or event's clip can be played: the same, plus `clip_url`.

The URLs are relative paths under Home Assistant's own address (`/api/opennvr/<site>/m/<token>`), so a phone can fetch them from anywhere it can reach Home Assistant. Each link is an OpenNVR-signed token for exactly one picture or clip, valid for the "notification link lifetime" option. The link is also signed by Home Assistant itself (`?authSig=`) for the same lifetime, so the relay is never open to anyone who can merely reach Home Assistant; the Companion apps fetch it as they do any HA attachment, and OpenNVR checks its own signature on every fetch.

The blueprint `blueprints/automation/opennvr/alert_notification.yaml` sends a phone notification with the picture and the clip. It filters by severity, camera and site mode, and supports quiet hours and a cooldown. The notification offers "Acknowledge" (which acknowledges the alert in OpenNVR) and "Live view".

## Dashboard cards
A card calls the websocket command `opennvr/card_session`. It gets back a credential that OpenNVR mints from the integration's token: read-only, limited to the cameras this entry shows, valid for at most ten minutes, and revoked together with the integration's token. The card then uses OpenNVR's API, events socket and WebRTC directly, which needs Home Assistant's origin in OpenNVR's `CORS_ORIGINS`. A browser that can't reach OpenNVR, for example through HA Cloud, can instead read through `/api/opennvr/<site>/passthrough/<path>`. That path is GET only, limited to the paths OpenNVR allows, and requires a Home Assistant login.

## Repairs
Home Assistant raises a repair, and clears it once fixed, when:
- the token expires within 7 days (the fix asks for a new token);
- the token may not be used from Home Assistant's address;
- the server is too old for the integration, or the integration too old for the server;
- OpenNVR advertises no WebRTC address other devices can reach (`MEDIAMTX_WEBRTC_HOSTS`);
- Home Assistant asked for an RTSP stream that OpenNVR doesn't publish;
- the two clocks differ by more than a minute;
- OpenNVR also publishes MQTT discovery while Home Assistant's MQTT integration is set up, so every entity would appear twice;
- OpenNVR's deprecated Home Assistant relay app is still on, so alerts would appear twice.

A token that no longer works (revoked, expired or missing a scope) starts Home Assistant's reauthentication instead.

## Development
**Tests** need Python 3.14.2 or newer on Linux or macOS (Home Assistant 2026.9 doesn't support Windows; use WSL or a container there). From this repository's root:

```sh
pip install "pytest-homeassistant-custom-component==0.13.365" "PyTurboJPEG==1.8.3" "pyopennvr==0.1.0"
python -m pytest -q -p no:cacheprovider --cov=custom_components.opennvr
```

CI (`.github/workflows/validate.yml`) runs the same tests, plus hassfest and the HACS action.

**Live and end-to-end testing** scripts are in the OpenNVR repository under [`scripts/ha-dev/`](https://github.com/open-nvr/open-nvr/tree/main/scripts/ha-dev): `run-ha.ps1` starts a dev Home Assistant with the integration mounted, and `e2e-ha.ps1` runs Home Assistant against a running OpenNVR through the config flow. They work on the integration's copy inside that repository (`integrations/home-assistant/hass-opennvr`), not on a clone of this one.
