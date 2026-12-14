# Manifest.json

## Available keys

> **Important**: All provided values are just examples. Do not copy them, instead use your own ones!

Only the keys listed here are allowed. Unknown keys are rejected, because LabyMod and LABY.net would silently ignore
them.

| Key                                | Description                                                                                          | Example value                                                                                     |
|------------------------------------|------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------|
| `server_name`*                     | Short server name (must match the directory name!)                                                   | `"laby"`                                                                                          |
| `nice_name`*                       | Nice server name                                                                                     | `"LabyMod"`                                                                                       |
| `direct_ip`*                       | Address players join, without wildcards (they belong into `server_wildcards`)                        | `"play.labymod.net"`                                                                              |
| `server_wildcards`                 | Wildcards the user can use                                                                           | `["%.laby.net", "%.labymod.net"]`                                                                 |
| `supported_languages`              | Supported languages on your server - Format: ISO 639-1                                               | `["de", "en"]`                                                                                    |
| `social.web`                       | [Website **URL**](Usages.md#social)                                                                  | `"https://labymod.net"`                                                                           |
| `social.web_shop`                  | [Shop **URL**](Usages.md#links)                                                                      | `"https://labymod.net/shop"`                                                                      |
| `social.web_support`               | [Support page **URL**](Usages.md#links), e.g. faq page                                               | `"https://labymod.net/support"`                                                                   |
| `social.twitter`                   | [Twitter **username**](Usages.md#social)                                                             | `"LabyMod"`                                                                                       |
| `social.tiktok`                    | [TikTok **username**](Usages.md#social)                                                              | `"LabyMod"`                                                                                       |
| `social.facebook`                  | [Facebook **username**](Usages.md#social)                                                            | `"LabyMod"`                                                                                       |
| `social.instagram`                 | [Instagram **username**](Usages.md#social)                                                           | `"LabyMod"`                                                                                       |
| `social.discord`                   | [Discord invite **URL**](Usages.md#social)                                                           | `"https://discord.gg/labymod"` *or* `"https://discord.gg/Wbg7rArky7"` ([Read more](#discord-url)) |
| `social.youtube`                   | [YouTube channel **URL**](Usages.md#social)                                                          | `"https://www.youtube.com/channel/UCSamgE1KYvC7qZn56T0J2yg"`                                      |
| `social.teamspeak`                 | [TeamSpeak server address](Usages.md#social)                                                         | `"ts.labymod.net"`                                                                                |
| `gamemodes`                        | [Gamemodes](Usages.md#gamemodes)                                                                     | [Gamemode object](#gamemode-object)                                                               |
| `chat`                             | Chat                                                                                                 | [Chat object](#chat-object)                                                                       |
| `discord.server_id`                | [Discord server id](Usages.md#one-click-discord-join-partner-only)                                   | `260471731809026048`                                                                              |
| `discord.rename_to_minecraft_name` | Boolean whether the user should be renamed when joining                                              | `false` (`true` only allowed for server partners)                                                 |
| `brand.primary`                    | [Primary brand color](Usages.md#colorize-your-page)                                                  | `"#008FE8"`                                                                                       |
| `brand.background`                 | [Background-color](Usages.md#colorize-your-page)                                                     | `"#0A56A5"`                                                                                       |
| `brand.text`                       | [Text color](Usages.md#colorize-your-page) (*must fit with the background color*)                    | `"#FFFFFF"`                                                                                       |
| `location.city`                    | [Server location: City](Usages.md#server-location)                                                   | `"Berlin"`                                                                                        |
| `location.country`                 | [Server location: Country](Usages.md#server-location)                                                | `"Germany"`                                                                                       |
| `location.country_code`            | [Server location: Country code](Usages.md#server-location) - Format: ISO 3166-1 alpha-2 (upper-case) | `"DE"`                                                                                            |
| `yt_trailer`                       | [YouTube trailer **embed ID**](Usages.md#server-trailer)                                             | `"vNF-ztQGnUo"`                                                                                   |
| `user_stats`                       | [User stats url](Usages.md#links)                                                                    | `"https://laby.net/@{userName}"` *or* `"https://laby.net/@{uuid}"`                                |
| `command_delay`                    | Delay of commands in ms when joining on the server and automatically executing a command             | `3000`                                                                                            |
| `party`                            | [LabyMod party](Usages.md#labymod-party) commands of your server                                     | [Party object](#party-object)                                                                     |

* Required values are: `server_name`, `nice_name` & `direct_ip`

### Chat object
| Key                      | Description                                    | Example value                                       |
|--------------------------|------------------------------------------------|-----------------------------------------------------|
| `message_formats`        | Regex for chat messages sent by players        | See below                                           |
| `direct_message_formats` | Regex for private messages, like from `/msg`   | [Direct message formats](#direct-message-formats)   |
```json
[
  "^§[a-f0-9](?<level>\\d+)(| §[a-f0-9](?<rank>\\S+)) §e(?<sender>[a-zA-Z0-9_]{2,16}) §f(?<message>.*)$"
]
```

**Example color and formatting code regex:**

| Description                           | Regex                                                                                                     |
|---------------------------------------|-----------------------------------------------------------------------------------------------------------|
| Any color code                        | `§[a-f0-9]`                                                                                               |
| Any formatting code                   | `§[k-or]`                                                                                                 |
| Any color or formatting code          | `§[a-fk-or0-9]`                                                                                           |
| Any color or formatting code in a row | Zero or one: `(§[a-fk-or0-9])?`<br/>At least one: `(§[a-fk-or0-9])+`<br/>Zero or more: `(§[a-fk-or0-9])*` |
| Player name                           | `[a-zA-Z0-9_]{2,16}`                                                                                      |

#### Direct message formats

The Laby Client can collect private messages in their own chat tab. It already knows the vanilla `/msg` messages and
the formats of common plugins. If your server shows private messages differently, add your formats here.

| Key        | Description                                                                 | Example value |
|------------|-----------------------------------------------------------------------------|---------------|
| `incoming` | Regex for private messages the player receives                              | See below     |
| `outgoing` | Regex for private messages the player sends                                 | See below     |
| `command`  | Command to write a private message, the Laby Client adds the name and text | `"/msg"`      |

```json
"direct_message_formats": {
  "command": "/msg",
  "incoming": [
    "^§8\\[§e(?<player>[a-zA-Z0-9_]{2,16}) §7» §eme§8\\] §f(?<message>.*)$"
  ],
  "outgoing": [
    "^§8\\[§eme §7» §e(?<player>[a-zA-Z0-9_]{2,16})§8\\] §f(?<message>.*)$"
  ]
}
```

- Each format needs the group `player`: the **other** player of the conversation, not the sender. `message` is the
  text. Both may contain color codes, the Laby Client removes them.
- The Laby Client checks the formats against the message with its color codes, like `message_formats`. Start a format
  with `^` and end it with `$`, otherwise it may also match a part of a normal chat message.
- `incoming` is checked before `outgoing`, so the two have to look different, e.g. by their words or colors. A format
  cannot know the name of the player, so `[Sender » Receiver]` in both directions does not work.
- For a direction with formats, the Laby Client only uses yours. Leave a list out to keep the built-in detection for
  that direction.
- `command` has to take a name, like `/msg` or `/tell`. Reply commands like `/r` do not work.

### Gamemode object

| Key        | Description                                                | Example value                              |
|------------|------------------------------------------------------------|--------------------------------------------|
| `name`*    | Gamemode nice name                                         | `"JumpWorld"`                              |
| `color`*   | Brand color                                                | `"#ADD8E6"`                                |
| `url`      | Gamemode description url / website related to the gamemode | `"https://www.timolia.de/games#jumpworld"` |
| `command`  | E.g. quickjoin-command                                     | `"/quickjoin jumpworld"`                   |
| `versions` | Restrict supported Minecraft versions for the gamemode     | `"1.17<1.19.1"`, `"1.8<*"`                 |

* Required values are: `name` & `color`

`versions` is a range written as `from<to`, where `*` leaves a side open. Several ranges can be separated by commas,
e.g. `"1.8<1.12.2,1.20<*"`. The gamemode key is also used for the path of the gamemode icon, so it may only contain
lowercase letters, digits, `-` and `_`.


### Party object

LabyMod players can form a party that works across servers. If your server has its own party system, list its
commands here and LabyMod mirrors the LabyMod party into it, so the members follow their leader into your gamemodes.
[Read more](Usages.md#labymod-party)

| Key        | Description                                                             | Example value                  |
|------------|-------------------------------------------------------------------------|--------------------------------|
| `invite`*  | Sent by the party leader to invite a member                             | `"/party invite {userName}"`   |
| `accept`*  | Sent by the invited member to accept the invite of the leader           | `"/party accept {userName}"`   |
| `leave`    | Sent by a member who leaves the party                                   | `"/party leave"`               |
| `kick`     | Sent by the party leader to remove a member                             | `"/party kick {userName}"`     |
| `disband`  | Sent by the party leader to dissolve the party                          | `"/party disband"`             |
| `transfer` | Sent by the party leader to hand the leadership over to another member  | `"/party transfer {userName}"` |
| `warp`     | Sent by the party leader to pull all members onto the leader's server   | `"/party warp"`                |
| `jump`     | Sent by a member to join the party leader on the leader's server        | `"/party jump"`                |

* Required values are: `invite` & `accept`

Every command must start with `/`. `{userName}` is replaced with the Minecraft name of the other player: the invited,
removed or new leader for `invite`, `kick` and `transfer`, and the party leader for `accept` and `jump` (leave it out if
your server accepts without a name). Only add commands your server actually supports - LabyMod sends them on behalf of
the player.

`warp` and `jump` are for networks that spread players over several lobbies: being in the same party does not put the
members on the same sub server yet. Leave both out if your party system already moves the members to their leader.

### Discord URL

We only support direct discord invite links, such as https://discord.gg/Wbg7rArky7 or https://discord.gg/labymod. Links
like https://labymod.net/dc are only supported for partner servers. The invite must never expire, and if you set
`discord.server_id`, it has to be the server the invite leads to.<br>
**Why?** Links directly from Discord can be validated well by us for up-to-dateness.

## Example manifest.json file

```json
{
  "server_name": "laby",
  "nice_name": "LabyMod",
  "direct_ip": "play.laby.net",
  "server_wildcards": [
    "%.laby.net"
  ],
  "supported_languages": [
     "en",
     "de"
  ],
  "social": {
    "web": "https://labymod.net",
    "web_shop": "https://labymod.net/shop",
    "web_support": "https://labymod.net/support",
    "twitter": "LabyMod",
    "tiktok": "LabyMod",
    "facebook": "LabyMod",
    "instagram": "LabyMod",
    "discord": "https://discord.gg/labymod",
    "youtube": "https://www.youtube.com/channel/UCSamgE1KYvC7qZn56T0J2yg",
    "teamspeak": "ts.labymod.net"
  },
  "gamemodes": {
    "jumpworld": {
      "name": "JumpWorld", 
      "color": "#FFA500",
      "url": "https://www.timolia.de/games#jumpworld",
      "command": "/quickjoin jumpworld16",
      "versions": "1.17<*"
    },
    "dna": {
      "name": "DNA",
      "color": "#ADD8E6",
      "url": "https://www.timolia.de/games#dna",
      "command": "/quickjoin dna",
      "versions": "1.8<*"
    }
  },
  "chat": {
    "message_formats": [
      "^§[a-f0-9](?<level>\\d+)( \\||§8 \\|) §[a-f0-9](?<sender>[a-zA-Z0-9_]{2,16})§r§7: §f(?<message>.*)$"
    ],
    "direct_message_formats": {
      "command": "/msg",
      "incoming": [
        "^§8\\[§e(?<player>[a-zA-Z0-9_]{2,16}) §7» §eme§8\\] §f(?<message>.*)$"
      ],
      "outgoing": [
        "^§8\\[§eme §7» §e(?<player>[a-zA-Z0-9_]{2,16})§8\\] §f(?<message>.*)$"
      ]
    }
  },
  "discord": {
    "server_id": 260471731809026048,
    "rename_to_minecraft_name": false
  },
  "brand": {
     "primary": "#008FE8",
     "background": "#0A56A5",
     "text": "#FFFFFF"
  }, 
  "location": {
     "city": "Walldorf",
     "country": "Germany",
     "country_code": "DE"
  },
  "party": {
    "invite": "/party invite {userName}",
    "accept": "/party accept {userName}",
    "leave": "/party leave",
    "kick": "/party kick {userName}",
    "disband": "/party disband",
    "transfer": "/party transfer {userName}"
  },
  "yt_trailer": "8asFIRe2HSw",
  "user_stats": "https://laby.net/@{userName}",
  "command_delay": 3000
}
```
