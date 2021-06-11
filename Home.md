A optional Discord Bot to provide additional features to Lands is available for download [here](https://www.spigotmc.org/resources/74047/).

### Setup instructions:
1. Stop your server.
2. Install Lands: https://www.spigotmc.org/resources/53313/
3. Install LandsDiscordBot: https://www.spigotmc.org/resources/74047/
4. Start the server to let the config file generate and then stop it again.
5. Create or edit an existing Discord application in your [Discord Developer Portal](https://discord.com/developers).\
   The bot requires the following scopes: bot, applications.commands\
   Required permissions: Manage Channels, View Channels, Send Messages, Manage Messages, Read Message History, Add Reactions ([Example](https://i.imgur.com/dWOB4jZ.png))\
   Also, the Server Members Gateway Intent ([Example](https://i.imgur.com/0ZSQzX7.png)) needs to be enabled for this application.
4. Insert the bot token into the LandsDiscordBot config.yml file, which is located at /plugins/LandsDiscordBot:
```
# Bot configuration
bot:
  # Enter your bot token here.
  # How to setup a Discord bot: https://discordpy.readthedocs.io/en/latest/discord.html
  token: 'kmpndewdoe2idsd3r2308rh2rjetruwd0932r'
```
5. Install a Discord <-> Minecraft link manager that hooks into the LandsDiscordBot plugin.
[DiscordSRV](https://www.spigotmc.org/resources/18494/) support is built into LandsDiscordBot. However you can also add support for other link manager plugins by hooking into the LandsDiscordBotAPI. While you can use the LandsDiscordBot without any link manager plugin installed, it is recommended to install one to be able to use all features of the bot.
6. Configure the chat category in the LandsDiscordBot config. To get the id of a Discord category or channel you must have the Developer Mode enabled in your Discord client. If there are channels in the category that don't belong to the LandsDiscordBot, please make sure to list them in the `keep_list` option to make sure they don't get deleted.
```
# Categories configuration
categories:
  land-chat:
    # Id of the category for the `/channel create <land>` command
    # This requires a long (number) id. You can use Discord developer mode to get these.
    id: 48721747756795882
```
7. You're now done.