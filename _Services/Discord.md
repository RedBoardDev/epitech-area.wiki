The Discord service allows you to connect your Discord server to HarmonieWeb. It works with a bot that you need to invite on your Discord server.

This service provides 2 triggers and 3 action.

## Triggers

### New message

This trigger is triggered when a new message is sent on a channel of your Discord server.

#### Fields

| Name | Type | Description |
| --- | --- | --- |
| Channel ID | Text | The channel id to watch for new messages |

### New member

This trigger is triggered when a new member joins your Discord server.

#### Fields

| Name | Type | Description |
| --- | --- | --- |
| Guild ID | Text | The server id to watch for new members |

## Actions

### Send message

This action sends a message on a channel.

#### Fields

| Name | Type | Description |
| --- | --- | --- |
| Channel ID | Text | The channel id where to send the message |
| Message | Text | The message to send |

### Create a text channel

This action creates a new text channel on a server.

#### Fields

| Name | Type | Description |
| --- | --- | --- |
| Guild ID | Text | The server id where to create the channel |
| Channel name | Text | The name of the channel to create |

### Create a voice channel

This action creates a new voice channel on a server.

#### Fields

| Name | Type | Description |
| --- | --- | --- |
| Guild ID | Text | The server id where to create the channel |
| Channel name | Text | The name of the channel to create |
