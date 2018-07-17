Sends message to discord via webhooks.

| Name | Example | Description |
| --- | --- | --- |
| enabled | true | Set to true or false to prevent this plugin from running |
| ServerRestarter | | A webhook URL for the ServerRestarter plugin to send messages on. |
| DownRecovery | | A webhook URL for the DownRecovery plugin to send messages on. |
| ServerUpdater | | A webhook URL for the ServerUpdater plugin to send messages on. |
| stale_message_seconds | | Don't retry failed message on the webhook that are older than this time in seconds. |
| force_test_discord | | Send a test message to every hook to test if it works. |