# nautilus-taildrop

A Nautilus script for sending files via Taildrop from the right-click menu.

## Requirements

`tailscale`, `zenity`, and `notify-send`. To send without sudo, run this once:

```
sudo tailscale set --operator=$USER
```

## Install

```
install -Dm755 send_via_taildrop.sh ~/.local/share/nautilus/scripts/"Send via Taildrop"
```

## Usage

Right-click files → Scripts → Send via Taildrop → choose a device.

Only online devices are listed. Folders are not supported.
