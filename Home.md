# Welcome to the Dynamic-Voice-Channels wiki!
## Getting started
1. Invite the bot by clicking [here](https://discord.com/api/oauth2/authorize?client_id=723665963123343480&permissions=286269440&scope=bot%20applications.commands)
2. Setup a new channel using `/dvc setup`
3. Test it out by joining the newly created voice channel
4. Set your settings for newly created channels:

|Setting|Command|Inheritance|Default|
|-|-|-|-|
|name|`/default name`|no|`@user's channel`|
|position|`/default position`|no|at the `bottom`|
|limit|`/default limit`|yes||
|bitrate|`/default bitrate`|yes||
|category|`/default category`|yes||
|region||yes||
|video quality||yes||
|permissions||yes||

*Inheritance means that this setting is copied from the joined channel*

## Commands
- [/dvc](https://github.com/Pawl-Patrol/Dynamic-Voice-Channels/wiki/dvc-commands)
- [/default](https://github.com/Pawl-Patrol/Dynamic-Voice-Channels/wiki/default-commands)
- [/blacklist](https://github.com/Pawl-Patrol/Dynamic-Voice-Channels/wiki/blacklist-commands)
- [/bot](https://github.com/Pawl-Patrol/Dynamic-Voice-Channels/wiki/bot-commands)
## Troubleshooting
### Permissions
Most of the time the bot isn't working because it is missing permissions. Make sure the bot has all required permissions.
- Use `/bot permcheck` to check for missing permissions
- Try out different permissions. E.g. the bot needs `connect` permissions to **delete** a channel (idk why either)
- If you trust this bot, try out administrator permissions (DO NOT TRUST BOTS JUST BECAUSE THEY'RE OPEN SOURCE)
### If it still doesn't work
Go to [issues](https://github.com/Pawl-Patrol/Dynamic-Voice-Channels/issues)