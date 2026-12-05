# Changelog

All notable changes to NetEmUp will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.1.6] - 2026-12-05
### Added
- Themes: **Settings → This app** gets a theme picker with System, Dark, Light, Dracula, Nord, Solarized Dark, EmUp Light, EmUp Dark and Catppuccin Latte, Frappé, Macchiato and Mocha. A theme shows as soon as it's picked and is kept on **Save**, and the window frame follows it.

## [0.1.5] - 2026-11-05
### Added
- Host names: remote addresses show the name the program looked up, with the address in grey, in Live, History and the connections list. On Linux they come from DNS answers and TLS server names, on Windows from the DNS client. History and the alert rule editor get a **Remote host** grouping and a filter that takes patterns (`*.example.com`).
- Sites: a **Site** grouping in History puts together the hosts of one site (`googlevideo.com` for `rr3---sn-….googlevideo.com`).
- Settings: a gear at the right of the status bar opens a dialog with the recording settings (capture interface on Linux, storage window, how long detailed and hourly history are kept), each showing where its value comes from, with **Reset**. Before a shorter retention is saved, the dialog says what it will delete. Changes apply without restarting the service. The app's own settings are there too: start at login, and turning off notifications for all alerts. Users who aren't administrators see the recording settings read-only.
- Who caused an alert: rate and quota alerts name their top programs and hosts in the notification ("Mostly firefox → …"), on the rule card and in Recent changes, and each one opens History.
- **Summary** tab: a day, week or month compared with the previous one, with bars per hour or day and the top programs and sites.
- CSV export of History's totals and connections.
- Copy menu on rows (right-click, the menu key or Shift+F10): program, PID, host, address, port or the whole row.

## [0.1.4] - 2026-11-05
### Added
- Capture health alerts, with four checks that fire and clear on their own: lost packets, too much traffic without a program, history not being written, and no traffic at all for a while. A **Capture health** rule is added once; if you delete it, it isn't added back. The app gets an editor and a card with the four checks, and notifications per check.
- The Live table groups by process, remote host, remote port, protocol or connection. Clicking a row opens its last hour in History.
- An **About** box, opened from the NetEmUp name in the status bar, with the app and service versions. The tray menu shows both versions too.

### Fixed
- The `netemup` command showed a zero duration as an empty value; it now shows `0s`.

## [0.1.3] - 2026-11-04
### Fixed
- Linux: installing or upgrading the `netemup` package warns when an older hand-made install (a unit in `/etc/systemd/system` or `/usr/local/bin/netemup`) would keep running instead of the packaged service.

## [0.1.2] - 2026-11-04
### Added
- New program alerts: a notification the first time a program uses the network, after a learning period (7 days by default), with an ignore list. In the editor, the preview lists the programs the rule would have reported in the last week, each with **Ignore**. The rule card shows the known programs and the latest new ones, and each program gets its own notification.
- `netemup programs` lists the programs seen using the network, newest first.

## [0.1.1] - 2026-11-04
### Added
- Tray icon: closing the window leaves the app running in the tray, so alert notifications keep showing. The tray menu reopens the window, quits, and turns **Start at login** on or off. Opening the app again shows the running one. On Windows the tooltip shows the current rates.

### Fixed
- Windows: traffic reported late by the system is now counted in the right time window instead of being missed.

## [0.1.0] - 2026-11-02
First release.

### Added
- Capture of all traffic of the computer, attributed to the program that sent or received it: Linux through `AF_PACKET` and `/proc`, Windows through ETW (TCP and UDP). No capture drivers needed.
- A background service (systemd on Linux, a Windows service with its own unprivileged account) that keeps the history in a local SQLite database, with hourly summaries kept longer than the detailed data.
- The `netemup` command: `run`, `top`, `flows`, `alerts`.
- Desktop app with a **Live** view (rates in and out, protocols, programs sorted by traffic), **History** (stacked graphs from one hour to 30 days or a custom range, grouped by program, process, remote host, port or protocol, with filters and drill-down) and **Alerts**.
- Alerts and quotas: rate rules and daily, weekly or monthly data quotas, with desktop notifications. Administrators can create, edit, switch off and delete rules from the app, with a preview against recorded traffic; notifications can be muted per rule.
- Linux packages (.deb and .rpm, for the service and for the app) and a Windows setup program with the app and the service.

[Unreleased]: https://github.com/BGuardian76/NetEmUp/compare/v0.1.6...HEAD
[0.1.6]: https://github.com/BGuardian76/NetEmUp/releases/tag/v0.1.6
