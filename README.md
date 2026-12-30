# Touchpad Reload

A tiny fix for laptops whose touchpad stops working after waking from sleep.

On some laptops the touchpad driver (`i2c_hid_acpi`) doesn't come back properly after suspend, so the pointer is dead until you reboot. This script reloads that driver automatically every time the laptop wakes up, so the touchpad works again without a reboot.

## Tested on

| | |
|---|---|
| **Laptop** | HP ENVY x360 |
| **OS** | Zorin OS 17.3 Core |

It should also work on other laptops and Linux distributions that use `systemd` and the `i2c_hid_acpi` touchpad driver. If it works on yours, please let me know (see [Feedback](#feedback)).

### Check whether your laptop uses the same driver

```bash
lsmod | grep i2c_hid_acpi
```

If this prints a line starting with `i2c_hid_acpi`, the fix is likely to work for you. If it prints nothing, your touchpad uses a different driver and this script won't help as-is.

## How it works

`systemd` runs every executable file in `/lib/systemd/system-sleep/` twice around each sleep: once before suspending (with the argument `pre`) and once after resuming (with the argument `post`).

The `touchpad-reload` script only acts on `post`, right after the laptop wakes up:

```sh
modprobe -r i2c_hid_acpi   # unload the touchpad driver
modprobe i2c_hid_acpi      # load it again
```

Unloading and reloading the driver re-initializes the touchpad, the same as what happens at boot. The script then writes the result, success or failure, to the system log.

## Installation

1. **Download the script.**
   Download the `touchpad-reload` file from this repository. The commands below assume it is in your `Downloads` folder; change the path if you saved it somewhere else.

2. **Open a terminal.**
   Press `Ctrl` + `Alt` + `T`.

3. **Install the script.**

   ```bash
   sudo install -m 755 ~/Downloads/touchpad-reload /lib/systemd/system-sleep/
   ```

   Enter your password when asked. This copies the script into the system-sleep folder, makes it executable, and makes `root` its owner. The owner matters because `systemd` runs the script as root, so other programs must not be able to change it.

4. **Test it.**
   Put the laptop to sleep, wake it up, and check that the touchpad works. No reboot is needed; the script is picked up on the next sleep.

## Uninstall

Delete the script:

```bash
sudo rm /lib/systemd/system-sleep/touchpad-reload
```

Your system goes back to its normal behavior on the next sleep.

## Troubleshooting

- **Touchpad still dead after waking:** make sure the file is executable and owned by `root` with `ls -l /lib/systemd/system-sleep/touchpad-reload` (it should start with `-rwxr-xr-x` and show `root root`).
- **Check whether the script ran:** after a sleep/wake cycle, run `journalctl -b -t touchpad-reload`. It should say `reloaded i2c_hid_acpi`; `failed to reload` means the driver could not be unloaded or loaded again.
- **Driver name is different:** if `lsmod | grep i2c_hid` shows a different module (e.g. `i2c_hid`), change the `MODULE=` line in the script to that name and install it again.

## Disclaimer

This script changes system files and reloads a kernel driver. Use it at your own risk, and keep backups of important data.

## Feedback

If this helped you, please consider giving the repository a ⭐.

Found a bug, have a question, or confirmed it works on another laptop or distro? Please [open an issue](https://github.com/shadowsnow124/touchpad-reload/issues).
