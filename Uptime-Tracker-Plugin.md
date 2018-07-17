Records the percentage of time the server has been online. If the server thrall is closed, this counts against the uptime percentage.

### Configuration
| Name | Example | Description |
| --- | --- | --- |
| enabled | true | Set to true or false to prevent this plugin from running |
| initial | |  unix timestamp of when the server uptime started to be recorded. Delete this to restart your uptime counter |

### Example Config
```ini
[UptimeTracker]
enabled = false
```