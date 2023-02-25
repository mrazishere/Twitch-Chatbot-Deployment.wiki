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
* Only 2 steps to add new commands: create a command.js file in `bot-commands` directory and call it on `channels/new-template.js`
* Every channel will have it's own node.js app in the `channels/` directory therefore existing channels can get access to new commands by editing its node.js file or redeploy them.

### Custom commands are available and can be configured by moderators and above:
* Add command: `!addcommand commandName commandResponse`
* Edit command: `!editcommand commandName commandResponse`
* Delete command: `!delcommand commandName`
* View command list: `!clist`
* Use `$counter in commandResponse` for the number of times the command was used
* Update counter: `!updatecounter commandName NewCount`

### How does Twitch bot function?
* This is all possible with [tmi.js](https://github.com/tmijs/tmi.js) package.
* It makes use of Twitch IRC which listens to all messaged in chat.
* So it's some logic programmed in the bot to set triggers and actions.

### Is this safe?
* The setup requires the bot to have it's own twitch account.
* The bot itself does not require elevated permission, it can perform just as a standard user.
* With an exception of message cooldown which requires at least a VIP or moderator role.
* As such, I don't recommend giving moderator role to the bot as it's very likely not required at all.