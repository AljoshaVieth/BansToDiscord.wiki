### Adding the plugin to your spigot server
1. Download the .jar file
2. Drop the .jar file into your _plugins_ folder
3. (Re)start your server
4. Adding your information to the _config.yml_ (read more below)
5. Restart your server
### How to create a discord bot
1. Go to [this website](https://discordapp.com/developers/applications/) of Discord and create an application
2. Open the Bot tab and add a bot
### How to add your bot to your server
1. Go back to **General Information** and copy your _Client ID_
2. Append your bot token to this url and open it in your web-browser.
`https://discordapp.com/api/oauth2/authorize?scope=bot&client_id=`
3. Select your Server and click _Authorize_
### Adding bot information to config.yml
1. Go back to the Discord Application [website](https://discordapp.com/developers/applications), go to the tab **Bot** and copy the _TOKEN_
2. Go to your _plugins/BanToDiscord_ folder and open the _config.yml_
3. Add your _token_ to the field _token_
`token: "YOUR_TOKEN"`
### Select the channels the bot should post to
1. Open **Discord**, go to **Settings** -> **Appearance** -> **Advanced** and activate _Developer Mode_
2. On your server, right-click on the channel you want the bot to post to and copy the **ID**
3. Simply add your _id_ to the field _ban-channel_ and / or _kick-channel_
`ban-channel: "YOUR_CHANNEL_ID"` `kick-channel: "YOUR_CHANNEL_ID"`