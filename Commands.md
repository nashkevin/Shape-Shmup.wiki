Command information can also be accessed in-game. Start by typing `/help`.

1. [Player Commands](https://github.com/nashkevin/EECS-393-Project/wiki/Commands/#player-commands)
 1. [Help](https://github.com/nashkevin/EECS-393-Project/wiki/Commands/#help)
 2. [Commands](https://github.com/nashkevin/EECS-393-Project/wiki/Commands/#commands)
 3. [Clear](https://github.com/nashkevin/EECS-393-Project/wiki/Commands/#clear)
 4. [Exit](https://github.com/nashkevin/EECS-393-Project/wiki/Commands/#exit)
 5. [Players](https://github.com/nashkevin/EECS-393-Project/wiki/Commands/#players)
 6. [Ping](https://github.com/nashkevin/EECS-393-Project/wiki/Commands/#ping)
 7. [Private Message](https://github.com/nashkevin/EECS-393-Project/wiki/Commands/#private-message)
 8. [Stats](https://github.com/nashkevin/EECS-393-Project/wiki/Commands/#stats)
 9. [Team](https://github.com/nashkevin/EECS-393-Project/wiki/Commands/#team)
 10. [Where](https://github.com/nashkevin/EECS-393-Project/wiki/Commands/#where)
2. [Debug Commands / cheats](https://github.com/nashkevin/EECS-393-Project/wiki/Commands/#debug-commands--cheats)
 1. [Bring](https://github.com/nashkevin/EECS-393-Project/wiki/Commands/#bring)
 2. [Give XP](https://github.com/nashkevin/EECS-393-Project/wiki/Commands/#give-xp)
 3. [Goto](https://github.com/nashkevin/EECS-393-Project/wiki/Commands/#goto)
 4. [Heal](https://github.com/nashkevin/EECS-393-Project/wiki/Commands/#heal)
 5. [Kick](https://github.com/nashkevin/EECS-393-Project/wiki/Commands/#kick)
 6. [Kill](https://github.com/nashkevin/EECS-393-Project/wiki/Commands/#kill)
 7. [Say](https://github.com/nashkevin/EECS-393-Project/wiki/Commands/#say)
 8. [Spawn](https://github.com/nashkevin/EECS-393-Project/wiki/Commands/#spawn)

## Player Commands
The following commands are available to all players.

### Help
The help command is designed to be an introduction to the command interface and displays a helpful message. When you use a brand new command line for the first time, help is usually the first thing you ask for.

#### Syntax
`/help [command]`

### Commands
Lists all available commands.

#### Syntax
`/commands`

### Clear
Clears the chat window.

#### Syntax
`/clear`

### Exit
Disconnects you from the server.

#### Aliases
`/quit`

#### Syntax
`/exit`

### Players
Lists the usernames of everyone playing.

#### Aliases
`/who`

#### Syntax
`/players`

### Ping
Requests a timed response from the server

#### Syntax
`/ping`

### Private Message
Sends a private message to a player.

#### Aliases
`/tell`

#### Syntax
`/pm username message`

### Team
Displays your current team or that of another player, or assigns you or that player to the given team.

#### Syntax
`/team [username] [red|blue]`

### Where
Displays your coordinates or the coordinates of another player. 

#### Aliases
`/locate`

#### Syntax
`/where [username]`

## Debug Commands / cheats
The following commands aren't intended for normal gameplay, as they can be used to gain quite an unfair advantage. However, they are made available for your testing pleasure.

### Bring
Brings a player to you or to another player or to coordinates.

#### Aliases
`/fetch`, `/summon`

#### Syntax
`/bring username [username|x y]`

### Give XP
Gives a player experience points. If no amount is given, levels the player up by one level.

#### Aliases
`/xp`

#### Syntax
`/givexp [username] [amount]`

### Goto
Sends you to a player or to coordinates.

#### Aliases
`/tp`

#### Syntax
`/goto [player|x y]`

### Heal
Heals a player to full heal or by a given amount.

#### Syntax
`/heal [username] [amount]`

### Kick
Disconnects another user from the server.

#### Syntax
`/kick username`

### Kill
Kills a player.

#### Syntax
`/kill username`

### Say
Sends a message to all connected players. Useful for server announcements.

#### Aliases
`/announce`, `/broadcast`

#### Syntax
`/say message`

### Spawn
Spawns an Agent at your location or given coordinates.

#### Aliases
`/create`

#### Syntax
`/spawn (Player|Pulsar|Scout) [x y]`