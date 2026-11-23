## Set up a local checkout

Use Python 3.13 to match the repository's CI. The isolated unit tests exercise parsers and transports without a live account or camera. Install Git and Python, then run the following in a terminal.

```sh
git clone https://github.com/jingle-jew/hubble-connected-home-assistant.git
cd hubble-connected-home-assistant
python3.13 -m venv .venv
. .venv/bin/activate
python -m pip install cryptography ruff
```

On Windows use `py -3.13 -m venv .venv` and activate it in PowerShell with `.\.venv\Scripts\Activate.ps1`. Contributors without write access can push their topic branch to a personal fork and open a pull request against this repository's default branch.

## Run the same Python checks as CI

```sh
ruff check custom_components tests tools
ruff format --check custom_components tests tools
python -m unittest discover -s tests -v
```

The workflow also runs Hassfest for Home Assistant integration metadata and a HACS repository check. The runtime manifest declares Home Assistant's stream and go2rtc dependencies. The unit-test environment above is sufficient for the synthetic tests. To exercise the real config flow, install your checkout's integration folder on a separate development Home Assistant instance using the [manual installation steps](https://github.com/jingle-jew/hubble-connected-home-assistant/wiki/Installation-and-configuration). Test through **Add integration** and the actual device page. [CI workflow](https://github.com/jingle-jew/hubble-connected-home-assistant/blob/ec125cd2e261159bf625c89bb5fd526e97c337da/.github/workflows/validate.yml) · [Manifest](https://github.com/jingle-jew/hubble-connected-home-assistant/blob/ec125cd2e261159bf625c89bb5fd526e97c337da/custom_components/hubble_connected/manifest.json)

## Where a change belongs

- **`custom_components/hubble_connected/`** contains config flow, cloud inventory, local commands, coordinators and entity platforms. **`orbweb/`** contains session establishment, mapping, validation and transport recovery. [Architecture](https://github.com/jingle-jew/hubble-connected-home-assistant/wiki/Architecture)
- **`tests/`** contains synthetic exchanges, error paths and model-specific regressions. For a changed setting, cover accepted values, a rejected value, acknowledgement handling and the resulting state where applicable.
- **`tools/`** contains standalone utilities. The clean-room packet decoder reports anonymous structure only. The owner provisioning utility is separate from Home Assistant's runtime.

## Prepare a pull request

Follow the existing module boundaries and Ruff configuration. Keep protocol changes narrow, validate message sizes and identities, and expose only specific verified controls. Use documentation addresses, locally administered synthetic MACs and invented camera identities in tests. Exclude vendor binaries, decompiled code, packet captures, real credentials and identifiers.

Describe what you observed on a device, which behaviour was reproduced in a synthetic test and which firmware or platforms remain unverified. If a result is still a hypothesis, keep it out of the supported-model table. Check the repository's contribution and security policies before posting, then complete the pull request template. [Contribution policy](https://github.com/jingle-jew/hubble-connected-home-assistant/blob/main/CONTRIBUTING.md) · [Pull request template](https://github.com/jingle-jew/hubble-connected-home-assistant/blob/ec125cd2e261159bf625c89bb5fd526e97c337da/.github/PULL_REQUEST_TEMPLATE.md) · [Security policy](https://github.com/jingle-jew/hubble-connected-home-assistant/blob/main/SECURITY.md)
