| Required | Notes |
| --- | --- |
| Linux host with systemd | session detection relies on `loginctl` |
| Root access | Bash Pass will not run without it |

| Semi-Required | Notes |
| --- | --- |
| `util-linux` (`script`) | required for `-audit` & `-wanted` |
| `dialog-utility` | required for `-assist` |