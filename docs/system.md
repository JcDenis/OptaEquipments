# System

[← Back to contents](README.md)

The **System** page is reserved to administrators.

![System menu](images/system.png)

## Application

- **Icon**, **owner** and **name** shown in the dashboard.
- **Watchdog**: number of seconds without news after which a device is considered offline (120 by default).
- **Session duration**: 6 hours, 24 hours or 30 days.
- **Update to MQTT / from MQTT**: publish every change of the application data to the MQTT broker, and accept changes coming from it.
- **Enable commands to devices**: when unchecked, the application keeps reading the devices but sends them nothing: no output command, no counter reset, no watchdog and no firmware update to the Opta devices, no relay command to the Teracom modules. Use it to run a second instance beside the production one. Setting the environment variable `OPTA_COMMANDS=false` disables commands whatever this option says.
- **Enable Telegram bot**: when unchecked, the [Telegram bot](telegram.md) sends no message, answers no command and stops listening to Telegram. Without a bot token in the `OPTA_TELEGRAM_BOT` environment variable, Telegram is disabled whatever this option says.
- **Reload application**: restarts the application logic.

## Tree structure

The whole description of the factory (plants, lines, equipments, components, settings…) can be:

- **saved** to, and **restored** from, the backup file of the server;
- **exported** to, and **imported** from, a JSON file on your computer.

An import adds or replaces the entries of the file and keeps the others. Live values (states of the components, last news of the devices) are not imported: they come back from the devices. The GMAO connection settings and the users are not part of this file (users have their own export in the Users page).

A last form deletes one single entry of the application data by its type and identifier. It bypasses the usual protections: use it only to repair an inconsistent tree.

## Opta firmware

Update the Arduino Opta devices over the air with an OptaLinker firmware (`.ota` file). Reserved to administrators.

Each Opta downloads the firmware of its own "Firmware file URL" (`updateUrl`, set in its web configuration page),
and reads the firmware version in the version file next to it (`.json` instead of `.ota`), 1 minute after boot then every hour.
It installs the firmware if this version is higher than its own.

The version file also gives the SHA-256 fingerprint of the firmware: OptaLinker 1.4.2 or later verifies it after the download
and cancels the update if the file is not the expected one (corrupted or replaced on the way).

| Firmware | Firmware URL to set on the Opta | Version file |
| --- | --- | --- |
| For all devices | `http://<server>:<port>/optafirmware.ota` | `/optafirmware.json` |
| Test | `http://<server>:<port>/optafirmware-test.ota` | `/optafirmware-test.json` |

### Firmware for all devices

1. Type the firmware version in **Version** (form `10401` for 1.4.1) and validate.
2. Choose the `.ota` file in **Upload a firmware**.

The firmware and its version are served on `/optafirmware.ota` and `/optafirmware.json`, and the version is announced
to all devices (MQTT `opta/distant/ota/version`) so that they check it now instead of waiting for the hourly check.
The current firmware is kept until a new file is uploaded. To replace the file of the current version, upload it again without changing the version.

### Test firmware

Test a new firmware on one device before proposing it to all devices:

1. Type the test firmware version in **Test version** and validate.
2. Choose the `.ota` file in **Upload a test firmware**: it is served on `/optafirmware-test.ota` and `/optafirmware-test.json`.
   To replace the test file with the same version, upload it again without changing the version.
   The notice shows the version and the size of the stored file.
3. On the Opta to test only, set the firmware URL to `http://<server>:<port>/optafirmware-test.ota`.
   It installs the test firmware (within an hour, or right after the upload if it is already set: devices are asked to check now).

Then:

* **Promote to all devices**: the test firmware becomes the firmware for all devices and is announced to all of them.
* **Remove test firmware**: removes the test firmware.

In both cases, set back the firmware URL of the test device to `/optafirmware.ota`.
A device never goes back to a lower version by itself: to go back after a bad test, propose a higher version.

Reading the version file needs OptaLinker 1.4.1 or later. Older devices only use the version announced by MQTT.

When commands are disabled (see Application above), nothing is announced to the devices.

## GMAO

Address, API key and daily send hour of the link with the maintenance management software, acceptance of the counter resets asked by the GMAO, connection test, manual send and state of the link. See [GMAO link](gmao.md).

## Orphans

Lists the data left behind by deleted items (component of an unknown equipment, setting of an unknown line, counter of an unknown family…) and cleans them, one by one or all at once.
