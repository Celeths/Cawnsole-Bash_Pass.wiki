## Requirements

| Required | Notes |
| --- | --- |
| Linux host with systemd | session detection relies on `loginctl` |
| Root access | Bash Pass will not run without it |

| Semi-Required | Notes |
| --- | --- |
| `util-linux` (`script`) | required for `-audit` & `-wanted` |
| `dialog-utility` | required for `-assist` |

## Installation

1. Clone the repo, or download from releases
2. Run the `install-bash-pass.sh` install script or install manually

**The install script copies `pass` into `/usr/local/bin` as the `bashpass` command**, alongside the `bash-pass-help` file it needs for `-help` (the app resolves its help text relative to its own location, so the two must stay side by side). To install somewhere else, pass the directory as an argument (it must be on `PATH`):

`sudo ./install-bash-pass.sh /custom/path`

**To remove the installed files: `sudo ./install-bash-pass.sh -uninstall`**