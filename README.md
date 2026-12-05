<img src="./assets/icon.png" width="96" height="96" alt="NetEmUp">

# NetEmUp

A network traffic monitor for Linux and Windows that counts every byte
entering and leaving your computer and tells you **which program** sent or
received it.

This repository hosts **installers and release notes only**. It is the
public download point for NetEmUp. Source code is developed elsewhere;
builds are produced locally and published here as
[GitHub Releases](../../releases).

## What it does

- **Live view**: current rates in and out, grouped by program, process,
  remote host, port, protocol or connection.
- **History**: stacked graphs from the last hour to 30 days or any custom
  range (hourly summaries are kept for 400 days by default), grouped by
  program, host, site, port or protocol, with filters, drill-down and CSV
  export.
- **Summary**: a day, week or month compared with the previous one, with the
  top programs and sites.
- **Alerts and quotas**: rate limits, daily/weekly/monthly data quotas,
  programs using the network for the first time, and capture health checks,
  with desktop notifications that say who caused them.
- **Host names**: remote addresses shown with the name the program looked up.
- **Tray icon**: keeps watching with the window closed, and can start at login.

A small background service does the capture and keeps the history in a local
SQLite database; the desktop app and the `netemup` command talk to it. The
service is the only part that needs elevated rights.

### Privacy

Only metadata is recorded: addresses, ports, host names, sizes and times.
Packet contents are never stored, encrypted traffic is not decrypted, and
nothing leaves your computer.

### No capture drivers

NetEmUp uses what the operating system already offers (`AF_PACKET` and
`/proc` on Linux, ETW on Windows). There is no libpcap, Npcap or WinPcap to
install.

## Download

Grab the latest files from the [Releases page](../../releases/latest):

| Platform | File |
|---|---|
| Windows 10/11 | `NetEmUp_<version>_x64-setup.exe` (app and service) |
| Debian, Ubuntu | `netemup_<version>-1_amd64.deb` (service and `netemup` command) and `netemup-app_<version>_amd64.deb` (desktop app) |
| Fedora, RHEL | `netemup-<version>-1.x86_64.rpm` (service and `netemup` command) and `netemup-app-<version>-1.x86_64.rpm` (desktop app) |

Each release also has a `SHA256SUMS` file to check the downloads with
`sha256sum -c SHA256SUMS --ignore-missing`.

## Install

**Windows:** run the setup program (it asks for administrator rights). It
installs the app and sets up and starts the NetEmUp service. Running a newer
setup program upgrades both. Uninstalling keeps the recorded data unless you
tick "Delete the application data".

**Linux** (glibc 2.34 or newer: Debian 12, Ubuntu 22.04, Fedora 35, RHEL 9
and later). The service is installed but **not started**:

```bash
sudo apt install ./netemup_*.deb ./netemup-app_*.deb      # Debian, Ubuntu
sudo dnf install ./netemup-*.rpm ./netemup-app-*.rpm      # Fedora, RHEL
sudo systemctl enable --now netemup                       # start recording
```

On a server, install only the `netemup` package and use the `netemup`
command (`netemup top`, `netemup flows`, `netemup alerts`). Upgrades restart
the service if it was running; removing the package keeps the recorded data
(`apt purge` deletes it too).

Changing alert rules and settings from the app needs an administrator: on
Linux, root or a member of the `wheel` group; on Windows, a member of
Administrators.

## Known limitations

- Traffic through a VPN is seen twice on Linux: in clear on the tunnel
  interface and encrypted on the physical one.
- On Windows only TCP and UDP are counted (no `ping`/ICMP), sizes are
  payload only, and the interface can't be chosen.
- Traffic of containers with their own network namespace is counted but not
  attributed to a program.
- Very short-lived connections can stay unattributed.

## Changelog

See [CHANGELOG.md](CHANGELOG.md) for release history.

## License

[MIT](LICENSE)
