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
rmmod i2c_hid_acpi      # unload the touchpad driver
modprobe i2c_hid_acpi   # load it again
```

Unloading and reloading the driver re-initializes the touchpad, the same as what happens at boot.

## Installation

1. **Download the script.**
   Download the `touchpad-reload` file from this repository. The commands below assume it is in your `Downloads` folder; change the path if you saved it somewhere else.

2. **Open a terminal.**
   Press `Ctrl` + `Alt` + `T`.

3. **Move the script into the system-sleep folder.**

   ```bash
   sudo mv ~/Downloads/touchpad-reload /lib/systemd/system-sleep/
   ```

   Enter your password when asked.

4. **Make the script executable.**
   `systemd` only runs scripts that are allowed to execute:

   ```bash
   sudo chmod +x /lib/systemd/system-sleep/touchpad-reload
   ```

5. **Test it.**
   Put the laptop to sleep, wake it up, and check that the touchpad works. No reboot is needed; the script is picked up on the next sleep.

## Uninstall

Delete the script:

```bash
sudo rm /lib/systemd/system-sleep/touchpad-reload
```

Your system goes back to its normal behavior on the next sleep.

## Troubleshooting

- **Touchpad still dead after waking:** make sure the file is executable with `ls -l /lib/systemd/system-sleep/touchpad-reload` (the permissions should include `x`, e.g. `-rwxr-xr-x`).
- **Check whether the script ran:** after a sleep/wake cycle, run `journalctl -b | grep -i i2c_hid` to see if the driver was reloaded.
- **Driver name is different:** if `lsmod | grep i2c_hid` shows a different module (e.g. `i2c_hid`), you can edit the script and replace `i2c_hid_acpi` with that name.

## Disclaimer

This script changes system files and reloads a kernel driver. Use it at your own risk, and keep backups of important data.

## Feedback

If this helped you, please consider giving the repository a ⭐.

Found a bug, have a question, or confirmed it works on another laptop or distro? Please [open an issue](https://github.com/shadowsnow124/touchpad-reload/issues).

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.
