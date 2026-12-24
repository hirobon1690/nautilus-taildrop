#!/bin/bash

notify() {
    notify-send --app-name=Taildrop Taildrop "$1"
}

die() {
    zenity --error --no-markup --title=Taildrop --text="$1"
    exit 1
}

mapfile -t files <<< "${NAUTILUS_SCRIPT_SELECTED_FILE_PATHS%$'\n'}"
for file in "${files[@]}"; do
    [[ -f $file ]] || die "Not a file: $file"
done

devices=$(tailscale file cp --targets 2>&1) || die "$devices"
mapfile -t online_devices < <(awk -F'\t' '!/offline/ { print $2 }' <<< "$devices")
[[ ${online_devices[0]} ]] || die "No devices are online."

device=$(zenity --list --title=Taildrop --text="Send to:" --column=Device "${online_devices[@]}")
[[ $device ]] || exit

notify "Sending to $device..."
error=$(tailscale file cp "${files[@]}" "$device:" 2>&1) || die "$error"
notify "Sent to $device"
