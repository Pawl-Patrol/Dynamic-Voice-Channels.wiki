## Default permissions
- The created channel inherits the permission overwrites of its parent
- The user who joined the channel gets permissions to `view`, `manage`, `connect` to and `speak` in the created channel
## /default name
Configures the default name of created channels
|Tag|Description|Example|
|-|-|-|
|@user|Replaced by the username of the person who joined the channel|`@user's channel` -> `Paul's channel`|
|@position|Replaced by the number of channels|`channel #@position` -> `channel #5`|
|@game|Replaced by the played game of the person who created the channel (no longer supported)|`[@game] Talk` -> `[Minecraft] Talk`|
|@[foo, bar]|Replaced by a random choice of the configured words|`@[good,bad] channel` -> `good channel`|
## /default limit
Configures the default limit of created channels
- Must be in range of 0-99
- Pass `0` to remove the limit
## /default position
Configures the default position of created channels
- at the `bottom` (default)
- at the `top`
- `below` the original channel
- `above` the original channel
## /default bitrate
Configures the default bitrate of created channels
- Must be greater than or equal to 8000
- Cannot be higher than your guild's limit
## /default category
Configures the default category of created channels
- your original channel's category by default
- if the category gets deleted afterwards, channels are created **without** a category 