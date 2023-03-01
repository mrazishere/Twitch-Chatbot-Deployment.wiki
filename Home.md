### What's this?
* This project aims to simplify twitch chatbot deployment.
* Bot owners will have the opportunity to deploy their bot on multiple channels with dedicated node.js instances for each channel.

### Bot-Deployment-Manager: How does this work?
* This is a node.js instance that listens to 2 commands(`!addme` & `!removeme`) only on it's own twitch chat(nowhere else).
* Therefore anyone who wish to have the bot on their channel, they can type the above command on the bot owner's chat.
* Bot owners can set the max number of channels for deployment or power it down to disable new deployments.
* Disabling the Bot-Deployment-Manager does not disable the bots that was already deployed as those run on it's own node.js instance
* Moderators and above can deploy/remove bots for other channels: `!addme channelName` or `!removeme channelName`

### OK, that's easy but how do commands work on the actual bot?
* The bot itself has some built-in commands however bot owners are free to add more commands as they wish.
* The commands are stored centrally in `bot-commands` directory, therefore all channels will have access to them.
* Only 2 steps to add new commands: create a command.js file in `bot-commands` directory(use ping.js as template)

### Custom commands are available and can be configured by moderators and above:
* Add command: `!acomm commandName commandResponse`
* Edit command: `!ecomm commandName commandResponse`
* Delete command: `!dcomm commandName`
* View command list: `!lcomm`
* Variables can be used in `commandResponse`:
  * $counter - (Number of times command used)
  * $user - (user who ran the command)
  * $user2 - (User mentioned in the command)
  * $percentage - (Random percentage)
  * $ynm - (Random yes, no or maybe)
  * `!updatecounter commandName NewCount` - Update the command counter

### How does Twitch bot function?
* This is all possible with [tmi.js](https://github.com/tmijs/tmi.js) package.
* It makes use of Twitch IRC which listens to all messaged in chat.
* So it's some logic programmed in the bot to set triggers and actions.

### Is this safe?
* The setup requires the bot to have it's own twitch account.
* The bot itself does not require elevated permission, it can perform sufficiently just as a standard user.
* With an exception of countdown command which might not show accurately due to message cooldown - fix: grant VIP or moderator role to bypass cooldown.
* As such, I don't recommend granting moderator role to the bot as it's not required at all.