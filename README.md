# JS8sked

**Change JS8Call's frequency on a schedule: 40 meters in the morning, 80 in the evening, and your net every Thursday.**

JS8sked tells JS8Call when to change frequency, then checks that the change really happened and tries again if it didn't. Schedules can repeat weekly or run only between two dates. It can also ask you before a band change, so you can switch antennas first.

## Download

Go to **[Releases](../../releases/latest)** and download `JS8sked-<version>-Setup.exe` (Windows 10 or 11, 64-bit).

This is a **test build** for a small group of testers.

## Install

1. Run the Setup file. Windows may show a blue **"Windows protected your PC"** box, because the installer isn't signed. Click **More info**, then **Run anyway**.
2. Finish the installer. It doesn't need administrator rights.

## Set up JS8Call (once)

JS8Call must already control your radio's frequency (CAT control).

1. In JS8Call, open **File > Settings > Reporting**. Under **API**, tick **Enable TCP Server API** and **Accept TCP Requests**, and leave the port at 2442. If you run several TCP apps for JS8, also increase **TCP Max Connections**.
2. Click OK and restart JS8Call.

## Use it

1. Start **JS8sked** from the Start menu, leave the address at `127.0.0.1` and port `2442`, and click **Connect**. The dot turns green.
2. Click **Add** and enter a name, frequency, time and days.
3. Select the schedule and click **Run Now** to try it. **Last Result** says whether JS8Call confirmed the change.

Leave JS8sked running: schedules only happen while it's open. It stops the PC going to sleep by itself.

The **TX after switch** and **Heartbeat ACK after switch** options work with JS8Call Plus only. **JS8Call 2.2.0 and 3.0.3 do not support them**, so leave both at **Leave as is** there. Frequency changes don't depend on them.

## Updating

Close JS8sked and run the new Setup file. Your schedules are kept.

## Uninstalling

Settings > Apps > Installed apps > JS8sked > Uninstall.

## Reporting problems

Press **Windows key + R**, type `%LOCALAPPDATA%\JS8sked` and press Enter. That opens the folder with `js8sked.log`. Attach that file and add a sentence on what you saw. Open an [issue](../../issues) or send it straight to the person who shared this link with you.
