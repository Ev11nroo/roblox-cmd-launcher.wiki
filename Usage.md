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