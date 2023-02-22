### Info
* Every bot instance including the Bot-Deployment-Manager is a node.js app.
* To easily manage each bot instance, [PM2](https://pm2.keymetrics.io/) is chosen because it is super easy to use.
* PM2 is a CLI tool

### Deployment commands - ONLY on bot's channel Twitch Chat
* Deploy(own channel): `!addme`
* Un-Deploy(own channel): `!removeme`
* Deploy(Other channels[Moderators & above]): `!addme channelname`
* Un-Deploy(Other channels[Moderators & above]): `!removeme channelname`
* `!removeme` will only power down the instance, manual delete is required.

### Basic PM2 Commands
* Status: `pm2 status`
* Start: `pm2 start id` or `pm2 start node.js`
* Stop: `pm2 stop id` or `pm2 stop node.js`
* Restart: `pm2 restart id` or `pm2 restart node.js`
* Delete: `pm2 delete id`
* View logs: `pm2 log`
* Flush logs: `pm2 flush`
* Use `all` to perform action on all instances, example: `pm2 restart all`
* GUI within CLI: `pm2 monit`

### channels/new-template.js
* This is the template file for new bot deployments
* When a new bot get's deployed, a copy of that file will be stored in the channels directory and renamed as channelname.js
* As such, each bot instance relies on it's own .js file to operate
* To ensure changes take effect on new deployments, the change has to be done on new-template.js

### ecosystem.config.js
* Whenever a new bot is deployed to a channel, the information is added to `channels/ecosystem.config.js` file
* If at any point pm2 instances were deleted by accident, below allows quick launch of all instances
* This file can be used with above command, example: `pm2 start channels/ecosystem.config.js`
* Note: This is only possible if the node.js file for the instances are still present in the `channels` directory

### Useful links
* [PM2 Startup - automatically starts pm2 on boot](https://pm2.keymetrics.io/docs/usage/startup/)