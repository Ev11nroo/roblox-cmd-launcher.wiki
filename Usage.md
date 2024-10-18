# Usage

# REFORMATTING IN PROGRESS

This guide will assume you have filled out `config.json` and already have Roblox set up on your device.

## Basic Method

Run this command in a terminal in the repository's directory: `node index.js`

After you run the program, copy the URI given and either:

- Paste the contents into your browser.
- Add as an argument to the Roblox executable. `RobloxPlayerBeta.exe [URI]`

## Auto Launching

**Make sure `writeToFile` is enabled for this to work.**

In the repository's directory, create a new file.

Give the file a certain file extension depending on your platform:

- Windows: The file should end with `.bat` with file extensions shown.
- Linux: The file should end with `.sh`.

Determine your current Roblox Player location:

- The location varies differently depending on your platform. These can be:

    - `C:\Program Files (x86)\Roblox\Versions\*\RobloxPlayerBeta.exe`
    - `C:\Users\youruser\AppData\Local\Roblox\Versions\*\RobloxPlayerBeta.exe`
    - `C:\Users\youruser\AppData\Local\Bloxstrap\Bloxstrap.exe`
    - Sober (Linux): `flatpak run org.vinegarhq.Sober`
    - Vinegar (Linux): `flatpak run org.vinegarhq.Vinegar player run` or `vinegar player run`

In the contents of that file, add the following to the file and make modifications if needed:

### Windows

```
@ECHO OFF

node index.js
<"uri.txt" set /p "uri="
C:\Program Files (x86)\Roblox\Versions\*\RobloxPlayerBeta.exe %uri%
```

### Linux

Make sure the bash script is executable.

```
#!/bin/bash

node index.js
flatpak run org.vinegarhq.Sober $(cat uri.txt)
```

Afterwards, run the following script file in your terminal.

## Adding as a Non-Steam Game (wip)