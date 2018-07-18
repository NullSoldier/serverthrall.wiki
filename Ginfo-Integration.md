Ginfo Integration allows you to track the position of players on your server in real time on the [Ginfo Map](https://conanexiles.ginfo.gg)

<img src="https://i.imgur.com/nN5SmqJ.jpg" width="65%" />

### Set up the Integration
1. You'll need to be the admin of a ginfo group
1. Open the panel of your group by clicking on your groups button in the left bar
1. Click on the "..." more button at the top right of the panel
1. Open the "Access Tokens" Menu
1. Create an access token
1. Copy your group's UID and access token to your **serverthrall.config** under the `ApiUploader` section

### Example Config
```ini
[ApiUploader]
enabled = true
ginfo_group_uid = <GROUP UID>
ginfo_access_token = <ACCESS TOKEN>
```