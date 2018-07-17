This plugin is used by other plugins to send messages to discord. This is where you'll configure all of your webhooks for discord. Add a new entry here as seen in the Example Config section below, where the name is the name of the plugin, and the value is the webhook URL you generated in discord that you want that plugin to use.

### Configuration
| Name | Example | Description |
| --- | --- | --- |
| enabled | true | Set to true or false to prevent this plugin from running |
| ServerRestarter | | A webhook URL for the ServerRestarter plugin to send messages on. |
| DownRecovery | | A webhook URL for the DownRecovery plugin to send messages on. |
| ServerUpdater | | A webhook URL for the ServerUpdater plugin to send messages on. |
| stale_message_seconds | | Don't retry failed message on the webhook that are older than this time in seconds. |
| force_test_discord | | Send a test message to every hook to test if it works. |

### Example Config
```ini
[Discord]
enabled = true
ServerRestarter = https://discordapp.com/api/webhooks/917...
DownRecovery = https://discordapp.com/api/webhooks/917...
ServerUpdater = https://discordapp.com/api/webhooks/441...
stale_message_seconds = 2
```