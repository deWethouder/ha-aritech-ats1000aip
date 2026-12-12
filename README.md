# Aritech ATS1000A-IP for Home Assistant

**English** · [Nederlands](README.nl.md)

[![Open in HACS](https://my.home-assistant.io/badges/hacs_repository.svg?owner=deWethouder&repository=ha-aritech-ats1000aip&category=integration)](https://my.home-assistant.io/redirect/hacs_repository/?owner=deWethouder&repository=ha-aritech-ats1000aip&category=integration)

Connect Home Assistant directly to an Aritech Advisor Advanced ATS1000A-IP over TCP. The integration runs entirely in Python.

The [protocol wiki](https://github.com/deWethouder/ha-aritech-ats1000aip/wiki) covers ATS-IP sessions, area and zone status bits, alarm command confirmation and the SIA+ receiver.

## Installation

For HACS, click **Open in HACS** above to add the custom repository. Install the integration, restart Home Assistant and continue at step 2. The green integration icon appears in Home Assistant 2026.3 and later.

1. For manual installation, copy `custom_components/aritech_ats1000aip` into `custom_components` in your Home Assistant configuration directory and restart Home Assistant.
2. Go to **Settings → Devices & services → Add integration** and select **Aritech ATS1000A-IP**.
3. Enter the panel IP address and TCP port (default **32000**). The integration checks that address and displays the model and firmware before requesting the key.
4. Enter the 24-digit encryption key and four-digit panel PIN. For zone monitoring, use a panel account with read access and select the option to save this PIN for monitoring. Otherwise Home Assistant uses the PIN once to discover which areas you can control.
5. Optionally enable the **SIA+ receiver (OH)**. The suggested TCP port is **12301** and the suggested SIA account is **123456**. Match the panel’s values and test interval. Leave the receiver disabled to set it up later.

Home Assistant stores the key and, if requested, a separate monitoring PIN in the integration configuration. The control PIN is used only for the current login. A default key or PIN triggers a warning under **Settings → System → Repairs**. The integration never scans network addresses or guesses PINs.

For an existing installation, use **Configure → Zone monitoring** to change or remove the read PIN. The integration reuses the configured address and key. **Reconfigure** displays the current encryption key. While you edit these settings, Home Assistant closes the existing panel session and pauses zone polling.

## Operation

- Each controllable area gets an `alarm_control_panel` entity. **Away** means full arm, **Home** means part arm 1 and **Night** means part arm 2. Enter your control PIN each time you arm or disarm. The panel checks permissions every time.
- With a saved read PIN, each accessible zone gets a binary sensor showing activation and, where available, assigned area numbers. One shared session polls zones every second. Without a saved read PIN, there are no zone sensors. The optional SIA+ receiver works independently.
- Motion sensors remain active for 30 seconds after the last detected movement. Each new detection extends the timer. This also applies if you set the Motion device class yourself. Other zones report their current state.
- The panel’s zone type determines the device class. If missing or generic, a clear name such as `Voordeur`, `PIR hal`, `Brand keuken` or `Paniek 1` may determine the icon. Ambiguous zones remain generic binary sensors. The `ats_zone_type` attribute holds the panel code when available.
- Without a read PIN, an area may show **Unknown** after a restart or disconnection until a direct reading or receiver report arrives.
- After login, each alarm action refreshes area names. Entity IDs remain stable and custom Home Assistant names take precedence.
- Home Assistant reads back the state after each action. If a temporary connection error occurs before transmission, it retries login once. A failure notification names the area and clears after the next confirmed action for that area. Only an explicit user request resends a transmitted command.
- If the panel blocks arming, Home Assistant shows the reason and, where possible, the zone or device name. If the panel acknowledges disarming but the status has yet to change, Home Assistant briefly polls the area again.

Firmware restrictions and panel permissions still apply. Use a regular panel account authorised for the required areas. Keep credentials outside the repository.

On the device page, **Diagnostics → Direct panel connection** tracks the monitoring session when a read PIN is stored. Otherwise it shows **On demand** until a control session is active.

### Maintenance from another app

Before signing in as an installer through the web app or TITAN, enable **Installer access** under **Configuration** on the Aritech device page. Home Assistant releases the direct connection and pauses zone reads and alarm control. The configured SIA+ receiver stays available.

After maintenance, sign out of the other app and disable **Installer access**. Direct zone polling also resumes automatically after 30 minutes. If the panel is still busy, the integration waits and tries again.

With a read PIN, **Last complete zone read** shows the last successful check of all configured zones. It refreshes roughly once a minute during normal polling and retains the last success after a disconnection. If configured, the receiver’s last online test and online status appear on the same page.

## Updates

See [GitHub Releases](https://github.com/deWethouder/ha-aritech-ats1000aip/releases) for version history. HACS offers published versions. [AGENTS.md](AGENTS.md) describes testing and publishing.

## Tests

```sh
python3 -m unittest discover -s tests -v
```

Protocol tests use a local mock panel and send no commands to a real panel.

## SIA+ receiver (PAC)

Under **Configure**, enable the local Osborne-Hoffman receiver (OH over TCP). Match the port, SIA account and test interval on the panel. The receiver accepts connections from the configured panel address. When migrating, first disable the previous receiver on that port. An existing OH configuration can supply the form values. The receiver runs independently of the PIN session.

- **Events** shows the latest SIA report and the latest arm or disarm report per area. Open an event to see its code, description and area. Repeated codes count as new events. Online tests appear only in **Diagnostics**.
- **Sensors** lists physical zones. **Diagnostics** shows the receiver connection, online test, mains power, smoke and water states. Existing text sensors for the latest report and arm state keep their entity IDs. New installations disable these text sensors by default.
- RP test reports update the online status and last test time. The receiver goes offline after the configured interval plus 30 seconds without a test.
- The latest report includes the event code, description and names supplied by SIA+. Periodic tests leave it intact. Each area’s latest arm or disarm report includes the time and names. The alarm entity also exposes these details as attributes.
- Reports with an area number stay with that area. Choose a fallback area for unnumbered reports or select **No area** to keep them as general reports. A single available area is preselected. User numbers in message text are separate from area numbers.
- Direct readings take priority. Without a control session, an explicit report can update state while the test connection is online. A generic **Partially armed** report cannot distinguish Home from Night.
- Accepted reports also appear on the existing Home Assistant event `sia_event_<port>_<account>`. Mains power, smoke and water have separate binary sensors. Arm and disarm reports can originate from the physical panel.

The OH receiver uses MIT-licensed code from [voskuh/pysiaalarm](https://github.com/voskuh/pysiaalarm/tree/62c691faebd796f12e37efd1355c7d83861dc262). The bundled source includes the licence in `_pysia/LICENSE.txt`.
