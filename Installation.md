# Installation

This project uses [node.js](https://nodejs.org/en/download). Installation is straight forward.

You may need to use the latest version.

Clone the repository with `git` or by downloading the ZIP or tar.gz archive.

```bash
git clone https://github.com/Ev11nroo/roblox-cmd-launcher
cd roblox-cmd-launcher
```

# Configuration

Open the repository’s directory, then copy and pase `example.config.json` and rename the copy to `config.json`.

Open `config.json`, you should see this in a text editor:

```json
{
    "writeToFile": false,
    "updateChecker": true,
    "command": null,
    "cookie": "your-roblox-cookie",
    "options": {
        "default": {
            "gameId": "any-game-id",
            "friendId": null,
            "privateServerAccessCode": null,
            "privateServerId": null,
            "linkCode": null,
            "serverId": null
        }
    }
}

```

You will need to fill out these fields to use this program.

## `cookie`

This field will require your Roblox account cookie.

> [!NOTE]
> No longer required after commit [4780e4c](https://github.com/Ev11nroo/roblox-cmd-launcher/commit/4780e4cb15a94b35280cc20e360b2e42241763f4) or in [1.0.6](https://github.com/Ev11nroo/roblox-cmd-launcher/releases/tag/1.0.6). Set `cookie` to `null` if you don't want to use a cookie.

> [!WARNING]
> Sharing your cookie with anyone can make your account vulnerable.

To get your cookie, you can use a desktop browser by doing these instructions on [roblox.com](https://www.roblox.com):

1. `Right Click on Page > Inspect (CTRL+SHIFT+I or F12) > Network` then refresh the page.
2. Click on a request under `Name` that isn't a picture, and go into the `Headers` tab.
3. Scroll down untill you see `Cookie:` and copy everything after the header and before the `Origin:` header.
- If you don't see a `Cookie:` header, try another request. `register-app-presence` is a good request with a cookie.

![Screenshot of a request's headers, showing where your Roblox cookie is found](https://github.com/Ev11nroo/roblox-cmd-launcher/blob/main/assets/cookie-example.png)

## `gameId`

**Arguments**: `-g`, `--gameId`

This field requires you get the ID for the game you want to launch.

In a browser, open the game's page on Roblox, and copy the chunk of numbers at the top of the URL. Then paste the ID into `config.json`

- Example: With the game [Brookhaven](https://www.roblox.com/games/4924922222/Brookhaven-RP), the link/URL of the game is `https://www.roblox.com/games/4924922222/Brookhaven-RP`. You will want to copy `4924922222` in the URL.

    - If the ID is invalid, Roblox will either crash, or put you in an infinite "Waiting for an available server" message.

## `writeToFile`

If `true`, your URI will be written to a text file called `uri.txt`

If `false`, your URI will be simply be displayed to copy from.

This can be used to auto launch the game, with tools such as `cat` on Linux.

Set to `false` by default.

## `privateServerAccessCode`

**Arguments**: `-p`, `--accessCode`

This identifies which private server to join to.

> [!NOTE]
> Private server access code must exist within the Game ID. Access to private server is required.
> **Using the private server ID from a generated link will not work.**

Refer to these Roblox API endpoints: 

- [https://games.roblox.com/v1/games/{placeId}/private-servers](https://create.roblox.com/docs/cloud/legacy/games/v1#/GameInstances/get_v1_games__placeId__private_servers)
- [https://games.roblox.com/v1/private-servers/my-private-servers](https://create.roblox.com/docs/cloud/legacy/games/v1#/VipServers/get_v1_private_servers_my_private_servers)
- [https://games.roblox.com/v1/private-servers](https://create.roblox.com/docs/cloud/legacy/games/v1#/VipServers/get_v1_private_servers) (deprecated)

Set to `null` by default.

## `friendId`

**Arguments**: `-f`, `--friendId`

The user ID to follow and join a game to.

> [!NOTE]
> The user must have permissions to be followed, and must have access to the server they are in.

Set to `null` by default.

## `command`

The executable for the program to launch with URI.

It may be a full path, or available in your `$PATH` environment variable.

The URI will get placed at the end of the `command` string.

Example strings:

- `RobloxPlayerBeta.exe`
- `flatpak run org.vinegarhq.Sober`
- `C:\path\to\Bloxstrap.exe -player`

Set to `null` by default.

## `serverId`

**Arguments**: `-s`, `--serverId`

The server ID to join to from a specific place.

Refer to [this Roblox API endpoint](https://create.roblox.com/docs/cloud/legacy/games/v1#/GameInstances/get_v1_games__placeId__servers__serverType_).

Set to `null` by default.

## `privateServerId`

**Arguments**: `-i`, `--privateServerId`

The private server ID to join to from a specific place.

Refer to these API endpoints:

- [https://games.roblox.com/v1/games/{placeId}/private-servers](https://create.roblox.com/docs/cloud/legacy/games/v1#/GameInstances/get_v1_games__placeId__private_servers)
- [https://games.roblox.com/v1/private-servers/my-private-servers](https://create.roblox.com/docs/cloud/legacy/games/v1#/VipServers/get_v1_private_servers_my_private_servers)
- [https://games.roblox.com/v1/private-servers](https://create.roblox.com/docs/cloud/legacy/games/v1#/VipServers/get_v1_private_servers) (deprecated)

Alternatively, grab the string of numbers from the URL bar when configuring a private server.

## `linkCode`

**Arguments**: `-l`, `--linkCode`

The code shown in generated private server links.

If the generated link looks like this:

`https://www.roblox.com/share?code=1398feadb0efc0ebdffe02a3038aec12&type=Server`

then you would add the value after `code` in the link.

```json
"linkCode": "1398feadb0efc0ebdffe02a3038aec12",
```

Set to `null` by default.

## `updateChecker`

Makes a request to `version.txt` on the repo to see if it's out of date.

Does not automatically update the program.

Set to `true` by default.

# Presets

**Arguments**: `-c`, `--preset`

> [!NOTE]
> Using a set preset will override any values set using the arguments

Since 1.1.0, multiple presets is allowed in `config.json` for those who don't want to use arguments all the time

You can now run the command `node index.js -c presetName` to get the values in the preset.

## Adding a Preset

> [!WARNING]
> Make sure to format the `.json` file correctly, otherwise it will fail to parse

Start by examining the `options` list in `config.json`:

```json
"options": {
    "default": {
        "gameId": "any-game-id",
        "friendId": null,
        "privateServerAccessCode": null,
        "privateServerId": null,
        "linkCode": null,
        "serverId": null
    }
}
```

Let's say we want to add a `crossroads` preset, the `options` list would look like this:

```json
"options": {
    "default": {
        "gameId": "any-game-id",
        "friendId": null,
        "privateServerAccessCode": null,
        "privateServerId": null,
        "linkCode": null,
        "serverId": null
    },
    "crossroads": {
        "gameId": 1818,
        "friendId": null,
        "privateServerAccessCode": null,
        "privateServerId": null,
        "linkCode": null,
        "serverId": null
    }
}
```

Now, if we run the command `node index.js -c crossroads`, it will use the `crossroads` preset.

Basically, just copy and paste the `default` preset, and rename the list to something else.