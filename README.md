# WinTAK Legio Mode Unicast

Legio Mode is a free WinTAK plugin that quickly configures UDP unicast routes and reporting preferences from a shared Excel workbook.

The same workbook can be distributed to multiple WinTAK devices. During import, the operator selects the local device name and Legio Mode automatically excludes that device from its own output list.

## Features

- Imports network routes from an `.xlsx` workbook.
- Creates WinTAK UDP inputs and outputs.
- Supports any number of output devices.
- Uses the same Excel configuration on every device.
- Lets the operator select the local device during import.
- Automatically excludes the local device from its own outputs.
- Configures the WinTAK Reporting Strategy.
- Configures reliable and unreliable reporting intervals.
- Creates a backup of the existing WinTAK configuration.
- Restores the configuration automatically when WinTAK starts.

## Compatibility

- WinTAK 5.7.0.142
- Windows x64
- Microsoft .NET Framework 4.8

The current package was built and tested against the WinTAK 5.7.0.142 SDK.

## Download

Download the latest package from the GitHub **Releases** section:

```text
Legio_Mode-1.0.0.0-5.7.0.142.wpk
```

An example configuration workbook is also available:

```text
Legio_Unicast_Routes_6666.xlsx
```

End users only need the `.wpk` package and their Excel configuration file. The standalone DLL is not required.

## Installation

1. Download the latest `.wpk` file from GitHub Releases.
2. Close WinTAK.
3. Open the `.wpk` file with the WinTAK Package Installer.
4. Complete the installation.
5. Start WinTAK.
6. Open **Plugins → Legio Mode**.

If the plugin was already installed, restart WinTAK after updating it.

## Using the Plugin

1. Open **Legio Mode** in WinTAK.
2. Click **Browse**.
3. Select the `.xlsx` configuration workbook.
4. Under **This device is**, select the local device.
5. Click **Apply**.
6. Close and restart WinTAK.

WinTAK loads the updated network configuration during startup. After restarting, verify the generated routes under:

- **Manage Inputs**
- **Manage Outputs**
- **Reporting Preferences**

## Excel Workbook Format

The plugin reads the first worksheet of an `.xlsx` file.

The workbook does not require a header row.

| Column | Purpose |
|---|---|
| A | Route name or reporting preference |
| B | IP address or input binding |
| C | UDP port or preference value |

### Example

| Column A | Column B | Column C |
|---|---|---:|
| INPUT UNICAST 6666 | 0 | 6666 |
| OUTPUT LUPO | 192.168.50.50 | 6666 |
| OUTPUT AQUILA | 192.168.50.230 | 6666 |
| OUTPUT TORO | 192.168.50.45 | 6666 |
| Reporting Strategy |  | Constant |
| Constant Reporting Rate (Reliable) |  | 208 |
| Constant Reporting Rate (Unreliable) |  | 280 |

The value `0` in the INPUT row binds the UDP input to all available local interfaces.

## Device Selection

Every device must have exactly one corresponding `OUTPUT` row.

For example:

```text
OUTPUT LUPO
OUTPUT AQUILA
OUTPUT TORO
```

When **LUPO** is selected as the local device, the plugin creates:

```text
INPUT:  udp://0:6666
OUTPUT: udp://192.168.50.230:6666
OUTPUT: udp://192.168.50.45:6666
```

The output pointing to LUPO itself is excluded automatically.

The same rule is applied when AQUILA, TORO, or another configured device is selected.

## Adding More Devices

The plugin supports any number of output devices.

Add one row for each device:

```text
OUTPUT <DEVICE_NAME> | <IP_ADDRESS> | <UDP_PORT>
```

Example:

| Column A | Column B | Column C |
|---|---|---:|
| OUTPUT FALCO | 192.168.50.60 | 6666 |
| OUTPUT ORSO | 192.168.50.70 | 6666 |
| OUTPUT LEONE | 192.168.50.80 | 6666 |

Device names should be unique.

## Reporting Preferences

The following reporting rows are supported:

| Preference | Example value |
|---|---|
| Reporting Strategy | Constant |
| Constant Reporting Rate (Reliable) | 208 |
| Constant Reporting Rate (Unreliable) | 280 |
| Send Location Over Network | true |
| Report Location before obtaining location fix | true |

Reporting intervals are expressed in seconds.

## Configuration Backup

Before modifying the WinTAK configuration, Legio Mode creates a timestamped backup in:

```text
%APPDATA%\WinTAK
```

Example:

```text
Config.legio-backup-YYYYMMDD-HHMMSS.xml
```

The active WinTAK configuration is stored in:

```text
%APPDATA%\WinTAK\Config.xml
```

## Troubleshooting

### Routes are not visible after clicking Apply

Restart WinTAK. Network inputs, outputs, and reporting preferences are loaded during WinTAK startup.

### The local device is not listed

Check that the Excel workbook contains an `OUTPUT` row for that device.

Example:

```text
OUTPUT LUPO
```

### The workbook cannot be imported

Verify that:

- The file extension is `.xlsx`.
- At least one valid INPUT row exists.
- At least one valid OUTPUT row exists.
- UDP ports are between `1` and `65535`.
- Every device name is unique.
- IP addresses and ports are placed in columns B and C.

### Diagnostic log

Plugin diagnostics are written to:

```text
%APPDATA%\WinTAK\legio-trace.log
```

## Example Scenario

Three WinTAK devices share the same Excel workbook:

| Device | IP address | UDP port |
|---|---|---:|
| LUPO | 192.168.50.50 | 6666 |
| AQUILA | 192.168.50.230 | 6666 |
| TORO | 192.168.50.45 | 6666 |

Each device imports the same file and selects its own name. Legio Mode creates the common UDP input and only the outputs pointing to the other devices.

## Disclaimer

Legio Mode is a community project and is not an official WinTAK or TAK Product Center component.

<img width="1057" height="1103" alt="image" src="https://github.com/user-attachments/assets/4c7c3427-b40b-4780-8b73-31c424cab9a8" />


