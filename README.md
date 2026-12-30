# EVE Intel Map

A lightweight 2D intel map for EVE Online, with threat coloring from chat-log intel channels.

This repository holds the downloads only.

## Install

1. Download the `.exe` from the [latest release](https://github.com/Spanky-McSpank/eve_intel_map_releases/releases/latest).
   Download the .exe under Assets. Ignore 'Source code', which has no program in it.
2. Run it. When asked, enter your intel channel name. Leave the chat log folder blank unless you moved EVE's logs:
   the app finds `Documents\EVE\logs\Chatlogs` by itself, also when Documents is in OneDrive.
   More channels can be added later in the app's Settings.
3. On first launch, the setup wizard asks for a license key, signs you in with EVE SSO, and downloads the EVE static data (SDE, about 600 MB).

Some security software scans a new program the first time it runs and can block its internet access for a few minutes.
If activation says it can't reach the license server, wait a few minutes and try again.

Windows 10 (version 1809 or later) or Windows 11, 64-bit.

## Windows SmartScreen

The installer is not code-signed, so Windows shows "Windows protected your PC".
Click **More info**, then **Run anyway**.

To check that your download is intact, compare its SHA-256 with the table below.
In PowerShell:

```powershell
Get-FileHash .\EVEIntelMap_Setup_v1.3.1_f7602c7.exe -Algorithm SHA256
```

| Release | File | SHA-256 |
|---|---|---|
| v1.3.1 | `EVEIntelMap_Setup_v1.3.1_f7602c7.exe` | `e64cb6f0443164f85740346c389c5293412be1f77276c1988ee959f3534dc282` |

Already installed? **Don't uninstall it.** Run the new installer over your current version: your sign-in, license and settings are kept.
If you did uninstall, enter the same license key again: it still works on the same PC.

## Early access: get a license

Send **exactly 1,000,000,101 ISK** to the character **Relance Haklar**, as a normal ISK transfer.
Nothing needs to go in the Reason field.

The exact amount is how your payment is recognised. Any other amount isn't matched automatically,
so if you sent a different amount, send an in-game EVE mail to Relance Haklar.

Your license key is sent automatically by in-game EVE mail to the character that paid, as soon as the payment is picked up. It is not instant.
EVE's wallet data can lag, so it can take up to about an hour (occasionally longer) for the payment to be picked up. Please allow time before asking.
If your key hasn't arrived after a few hours, send an in-game EVE mail to Relance Haklar.

The license is perpetual, per install (one key activates one PC), with no warranty.
This is an early-access release.

## Problems

Send an in-game EVE mail to Relance Haklar.
