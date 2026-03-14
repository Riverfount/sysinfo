# SysInfo Plugin for DMS

A plugin that displays the running kernel version and system uptime in the DMS bar.

![SysInfo plugin](assets/sysinfo-panel.png)

## Installation

```
mkdir -p ~/.config/DankMaterialShell/plugins/
git clone https://github.com/riverfount/SysInfo ~/.config/DankMaterialShell/plugins/sysinfo
```

## Usage

1. Open DMS Settings `Super + ,`
2. Go to the "Plugins" tab
3. Enable the "SysInfo" plugin
4. Add the "sysinfo" widget to your DankBar configuration

## How it works

The kernel version is read once at startup via `uname -r`.

The uptime is read from `/proc/uptime` and refreshed every 60 seconds. The output is adaptive:

- `3d 2h 15m` when the system has been running for days
- `5h 42m` when it's been running for hours
- `38m` shortly after boot

## Files

- `plugin.json` — Plugin manifest and metadata
- `SysInfo.qml` — Main widget component

## Compatibility

| Component | Version |
|-----------|---------|
| DankMaterialShell | 1.4.x+ |
| Quickshell | latest |
| Compositor | niri, Hyprland, Sway (any Wayland) |

## Troubleshooting

If the plugin fails to enable after editing the QML file, the DMS may be serving a cached version from memory. A full service restart is required:

```bash
rm -rf ~/.cache/quickshell/
rm -rf ~/.cache/DankMaterialShell/
systemctl --user stop dms.service
systemctl --user start dms.service
dms ipc call plugins enable sysinfo
```

## About

Built on EndeavourOS with niri as the Wayland compositor.  
Read the full development story at [riverfount.dev.br](https://www.riverfount.dev.br/posts/primeiro_plugin_niri_danklinux/).
