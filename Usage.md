# Usage

After your `config.json` is filled out, open a terminal (ex. Command Prompt) and follow the instructions.

1. Go to the directory the program is contained in.

    - This can be done with the command `cd` in all operating systems.

2. Type in `node index.js` into the terminal.

    - You can also add a game ID to the end, like `node index.js 738339342` which will override `gameId` in `config.json`.

3. Open another terminal window or tab, and go to your Roblox Player installation directory (not Studio!) and type in the executable's name.

    - This will be `RobloxPlayerBeta.exe`

    - Common paths include:

        - `C:\Program Files (x86)\Roblox\Versions\version-[whatever]\RobloxPlayerBeta.exe`

        - `C:\Users\[user]\AppData\Local\Roblox\Versions\version-[whatever]\RobloxPlayerBeta.exe`

        - If you're using [Bloxstrap](https://github.com/pizzaboxer/bloxstrap/). your path may be `C:\Users\[user]\AppData\Local\Bloxstrap\Versions\version-[whatever]\RobloxPlayerBeta.exe`

    - For Linux users, this may be a PATH executable, like `vinegar player run` or `flatpak run org.vinegarhq.Vinegar player run`

4. Go to the first terminal, and run the command.

5. Copy the play token displayed or in `playtoken.txt` and paste that into the second terminal at the end of the command.

    - Your play token will look something like this: `roblox-player:1+launchmode:play+gameinfo:authentication-ticket+launchtime:1706481700+placelauncherurl:https%3A%2F%2Fassetgame.roblox.com%2Fgame%2FPlaceLauncher.ashx%3Frequest%3DRequestGame%26browserTrackerId%3Dwhatever%26placeId%3D6243699076%26isPlayTogetherGame%3Dfalse%26joinAttemptId%3Dwhatever%26joinAttemptOrigin%3DPlayButton+browsertrackerid:whatever+robloxLocale:en_us+gameLocale:en_us+channel:`

    - Example: `C:\Program Files (x86)\Roblox\Versions\version-[whatever]\RobloxPlayerBeta.exe roblox-player:1+launchmode:play+gameinfo:authentication-ticket+launchtime:1706481700+placelauncherurl:https%3A%2F%2Fassetgame.roblox.com%2Fgame%2FPlaceLauncher.ashx%3Frequest%3DRequestGame%26browserTrackerId%3Dwhatever%26placeId%3D6243699076%26isPlayTogetherGame%3Dfalse%26joinAttemptId%3Dwhatever%26joinAttemptOrigin%3DPlayButton+browsertrackerid:whatever+robloxLocale:en_us+gameLocale:en_us+channel:`

6. Run the command in the second terminal.

After that, Roblox should open with your game successfully!

# Usage for the Steam Deck

For some reason, if you want to run Roblox on the [Steam Deck](https://www.steamdeck.com/) in Gaming Mode, you can do that with this program!

This can also be done with regular Steam, for quick launching.

- Note: This guide assumes you have a Linux distro, and have followed the [Installation](https://github.com/Ev11nroo/robloxlaunch-via-terminal/wiki/Installation) instructions.

Follow the instructions:

1. Install a Roblox runtime, like [Vinegar](https://github.com/vinegarhq/Vinegar).

    - The guide will assume you are using Vinegar.

2. Go to Desktop Mode, and change `writeToFile` to `true` in `config.json`

2. Add a Non-Steam Game in Steam.

    - Recommened to add a Flatpak program to save typing, but any program will work.

3. Go to the Non-Steam Game's properties.

4. Change `Target` to the following: `"/usr/bin/flatpak"`

    - If you compiled Vinegar instead of using the Flatpak version, change to `"/usr/bin/vinegar"`

5. Change `Start In` to the directory where `index.js` is located.

    - Example: `/home/deck/Desktop/robloxlaunch-via-terminal` (quotes are not needed)

6. In `Launch Options`, type in the following: `/usr/bin/node index.js && %command% run org.vinegarhq.Vinegar player run $(cat playtoken.txt)`

    - If you are using the compiled version, use: `/usr/bin/node index.js && %command% player run $(cat playtoken.txt)`

    - Command line arguments work too: `/usr/bin/node index.js 3915426994 && %command% run org.vinegarhq.Vinegar player run $(cat playtoken.txt)`

    - It may be better to use `;` instead of `&&` depending on your usage: `/usr/bin/node index.js; %command% run org.vinegarhq.Vinegar player run $(cat playtoken.txt)`

Press the Play button, and Roblox should launch with your game opening!