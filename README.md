# oura-panel
A dedicated ESP32 e-paper dashboard for visualizing Oura Ring health data.

## Use this repo

1. Install [PlatformIO](https://platformio.org/) and Python 3.
2. Copy the secret templates and fill in Wi-Fi plus your Oura application credentials. See [Oura API Setup](#oura-api-setup).
3. Copy `scripts/authorize.example.py` to `scripts/authorize.py`, put the same Oura client id and client secret in that copy, and run it once to generate the refresh token.
4. Build and upload the `firebeetle2` environment.

`include/secrets.h`, `src/secrets.cpp`, and `scripts/authorize.py` stay on your machine. They are listed in `.gitignore`. Commit only the `*.example` files.

## Hardware
- [DFRobot FireBeetle 2 ESP32-E](https://www.dfrobot.com/product-2195.html) (or FireBeetle ESP32 with micro-USB)
- [Waveshare 7.3inch 7-Color E-Paper Display](https://a.co/d/09qF06k0) (with e-Paper HAT / ACeP panel)
- [Waveshare Universal e-Paper Raw Panel Driver Shield](https://a.co/d/7kTwsXB)
- [3.7V LiPo battery](https://a.co/d/02BPgz2V) (compatible with FireBeetle's JST-PH2.0 connector)
- [3D printable enclosure / frame](https://www.thingiverse.com/thing:4765790)

## Wiring
Waveshare -> FireBeetle:
BUSY -> 14/D6
RST  -> 25/D2
DC   -> 22/SCL
CS   -> 13/D7
SCLK -> 18/SCK
DIN  -> 23/MOSI
GND  -> GND
VCC  -> 3V3

3.7V LiPo battery -> FireBeetle:
- JST port (but make sure to match the polarity, red is positive, black is negative, so you may need to reverse the polarity by rewiring the plug so that red is positive and black is negative)

## Oura API Setup

OuraPanel uses the [Oura API v2](https://cloud.ouraring.com/v2/docs) with OAuth2 authentication to access your ring data.

### 1. Register an Application

1. Sign in to your Oura account at [cloud.ouraring.com](https://cloud.ouraring.com/).
2. Navigate to **[My Applications](https://cloud.ouraring.com/oauth/applications)**.
3. Click **New Application** and fill in the required fields:
   - **App Name** — e.g. `OuraPanel`
   - **Description** — a brief summary of what the app does
   - **Redirect URI(s)** — set this to `http://localhost:8585/callback`
   - **Scopes** — select the data types you need access to. OuraPanel uses:
     - `daily` — sleep, activity, and readiness summaries
     - `heartrate` — heart rate time-series data
     - `personal` — age, weight, height
     - `email` — email address of the user
     - `spo2Daily` — blood oxygen averages
     - `session` — guided/unguided sessions
     - `workout` — workout summaries
     - `tag` — user entered tags
4. Click **Save** to create the application.

### 2. Get Your Client ID and Client Secret

After saving, your application page will display two values:

| Field             | Description                                      |
|-------------------|--------------------------------------------------|
| **Client ID**     | A public identifier for your application.        |
| **Client Secret** | A private key used to exchange tokens. **Keep this secret — never commit it to version control.** |

Copy both values. You will need them to configure OuraPanel.

### 3. Configure OuraPanel

Copy the tracked templates. The copies are gitignored:

```sh
cp include/secrets.example.h include/secrets.h
cp src/secrets.cpp.example src/secrets.cpp
```

Edit `src/secrets.cpp` and replace the Wi-Fi and Oura client placeholders. Leave `OURA_REFRESH_TOKEN` as the placeholder until the next step. `include/secrets.h` only declares those values. Do not put credentials in it.

```cpp
const char* WIFI_SSID          = "your-wifi-ssid";
const char* WIFI_PASSWORD      = "your-wifi-password";
const char* OURA_CLIENT_ID     = "your-client-id-here";
const char* OURA_CLIENT_SECRET = "your-client-secret-here";
const char* OURA_REFRESH_TOKEN = "your-refresh-token-here";
```

### 4. Generate the refresh token

`scripts/authorize.example.py` is the one-time OAuth helper. Copy it, put the same client id and client secret in the copy, then run it from the repo root:

```sh
cp scripts/authorize.example.py scripts/authorize.py
# edit CLIENT_ID and CLIENT_SECRET in scripts/authorize.py
python3 scripts/authorize.py
```

`scripts/authorize.py` is gitignored so those Oura credentials stay off GitHub. The script uses only the Python standard library.

It opens your browser to Oura's consent page. The redirect URI must be `http://localhost:8585/callback`. After you grant access, the script exchanges the code for tokens and writes the refresh token into `src/secrets.cpp` on the `OURA_REFRESH_TOKEN` line. It also prints that line. Create `src/secrets.cpp` from the example before you run the script, or the write step warns and you have to paste the printed line yourself.

The ESP32 uses this refresh token as a bootstrap token to obtain an access token and a replacement refresh token on first boot. Oura refresh tokens are rotating and single-use, so the device must preserve the latest refresh token in NVS. After first boot, the token in `src/secrets.cpp` is stale by design and should only be used again if you intentionally re-authorize.

Tokens are persisted in NVS, so normal reboots, power loss, and standard `pio run -e firebeetle2 -t upload` firmware uploads should not require re-authorization. Full flash erase operations, partition changes, NVS corruption, or revoked app access will break the token chain and require running the authorization script again.

> **Note:** Applications are limited to **10 users** before requiring [approval from Oura](mailto:api-support@ouraring.com). There is no limit after approval.

### 5. Build & Upload

This is a [PlatformIO](https://platformio.org/) project targeting the DFRobot FireBeetle 2 ESP32-E.

```sh
# Build
pio run -e firebeetle2

# Upload to the board
pio run -e firebeetle2 -t upload

# Open serial monitor (115200 baud)
pio device monitor -b 115200
```

All dependencies (ArduinoJson, GxEPD2, Adafruit GFX) are managed automatically by PlatformIO via `platformio.ini`.

### Tests

Run host-side unit tests for shared helper logic:

```sh
pio test -e native
```

Run the firmware build smoke test:

```sh
pio run -e firebeetle2
```

## How It Works

On each boot the device:

1. Connects to WiFi and syncs time via NTP
2. Checks whether the current time is inside the refresh window (`8:00am` to `8:00pm`)
3. Refreshes the OAuth2 access token (or loads one from NVS)
4. Fetches Oura data for sleep, readiness, activity, resilience, vitals, and sleep trends
5. Renders the dashboard on the e-paper display
6. Enters deep sleep until the next configured interval boundary during the active window

The e-paper display retains its image while the ESP32 sleeps, so the dashboard is always visible with near-zero power draw between refreshes.

Outside the active window, the device uses the configured inactive refresh interval.

## Configuration

Edit these values in `src/main.cpp` to match your timezone and preferences:

| Constant | Default | Description |
|----------|---------|-------------|
| `UTC_OFFSET_SEC` | `-6 * 3600` | UTC offset in seconds |
| `DST_OFFSET_SEC` | `3600` | DST adjustment (0 to disable) |
| `ACTIVE_REFRESH_INTERVAL_MINUTES` | `30` | Refresh cadence during active hours |
| `INACTIVE_REFRESH_INTERVAL_MINUTES` | `60` | Refresh cadence outside active hours |
| `REFRESH_START_HOUR` | `8` | First allowed refresh hour (local time) |
| `REFRESH_END_HOUR` | `20` | End of allowed refresh window (local time, exclusive) |

## Dashboard Contents

The current dashboard includes:

1. Sleep, Readiness, Activity, and Resilience headline panels
2. Last Night stats and sleep stages
3. Vitals summary
4. Multi-day sleep trend graph and averages
5. Last sync time and battery status in the header

For full authentication details, see the [Oura Authentication Docs](https://cloud.ouraring.com/docs/authentication).
