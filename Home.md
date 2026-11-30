# Overview

vATIS-Sync downloads the real-world D-ATIS for the airports in your vATIS profile from [atis.info](https://atis.info)
and writes it into the *Airport Conditions* and *NOTAMs* fields of your vATIS stations. It repeats this on a fixed
interval (5 minutes by default) until you stop it.

Before writing, it removes text that doesn't apply on VATSIM (Flight Service, drone and laser reports, TFR pointers)
and applies your own rules and frequency settings. See [Rules](https://github.com/hattoriganso/vATIS-Sync/blob/main/docs/rules.md).

## Requirements

- Microsoft Windows 11, version 24H2 or later. Windows 10 may work, but it's unsupported.
- The [.NET Desktop Runtime 10](https://dotnet.microsoft.com/download/dotnet/10.0).
- An internet connection.
- [vATIS](https://vatis.app), with your facility profile open.
- Each station to sync must have a preset named exactly `D-ATIS`. Stations without one are skipped.
- The airport must have a D-ATIS on atis.info. Otherwise it shows **No D-ATIS available**.

## The main window

<img width="1182" height="778" alt="overview" src="https://github.com/user-attachments/assets/9e1713b8-4a1f-48da-9073-50a3ab80c954" />

**Top bar**

- **Start** / **Stop**: starts or stops syncing.
- Status: what the sync is doing (for example **Up to date**, *Waiting for the next refresh.*).
- Sun or moon button: light or dark theme. See [Appearance](https://github.com/hattoriganso/vATIS-Sync/blob/main/docs/appearance.md).
- Gear button: opens **Settings**.

**Left column**

- **Overview**: the page shown above.
- **Airports**: one entry per airport in your vATIS profile, with its status under the code. The dot is filled when a
  station of the airport is connected. Click an airport to open its page. See
  [Airports](https://github.com/hattoriganso/vATIS-Sync/blob/main/docs/airports.md).
- **Refresh**: reads your vATIS profile again. Use it after adding a station in vATIS.

**Overview page**

- **Last sync** / **Next sync**: when the last refresh ran and when the next one will.
- **Your stations**: each station, whether it's connected in vATIS, its D-ATIS status, and when it was last updated.
- **Log**: what the app has done in this session. **Open log folder** opens the saved log files. **Clear** empties the
  Log on screen only. See [Log files](https://github.com/hattoriganso/vATIS-Sync/blob/main/docs/logs.md).

## Syncing

1. Open vATIS with your profile. If you don't, vATIS-Sync opens it when you press **Start**, as long as **Open vATIS
   for me if it is not running** is ticked in **Settings** (it is by default).
2. Open vATIS-Sync. Your airports appear in the left column once vATIS is open.
3. Press **Start**.

On Start, the app connects ATIS stations in vATIS, 4 at most. The **Connecting** tab of **Settings** sets how many
and which: the airports you list there, otherwise the position you last used in CRC, otherwise every D-ATIS station in
your profile.

Press **Stop** to stop syncing. Connected stations stay connected, and the text already in vATIS stays as it is.

Closing the window keeps the app running in the tray. To quit, right-click the tray icon and choose **Exit**.

## Runway changes

When a real-world D-ATIS update would change the runways or approaches of a connected ATIS, the app doesn't write
that airport. It shows this strip in a corner of the screen instead:

<img width="543" height="72" alt="review-strip" src="https://github.com/user-attachments/assets/51980ac0-28c0-44ea-b373-4130976da110" />

**Review** opens a window with the current and new text side by side, where you choose one of:

- **Apply**: writes the new text.
- **Disregard**: keeps the text that's on the air. You're asked again only if the real-world D-ATIS changes again.
- **Disregard *airport* for this session** (the button shows the airport's code): keeps the text that's on the air
  and stops asking about that airport until you stop and restart the sync.

**Later** hides the strip for 3 minutes by default (1 to 30, in **Settings**). Other airports keep syncing while one
waits. A runway change is never written without your approval, and no setting changes that. See
[Approving changes](https://github.com/hattoriganso/vATIS-Sync/blob/main/docs/approval.md).
