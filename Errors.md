# Errors

> [!WARNING]
> This page is currently outdated

Any problem that can happen with the program. This is a list of all the errors with their return codes. An HTTP Status Code is also given. (1.0.4.3+)

Check [status.roblox.com](https://status.roblox.com) to see if Roblox is at fault.

## XCSRF Token could not be grabbed (1)

This error occurs when the program fails to get your XCSRF token.

> [!NOTE]
> An XCSRF token is essentially a "second token" alongside your Roblox cookie. It is required to get the token in order to the complete the requests.

This error can generate if:

   - Your Roblox cookie is invalid.
   - Issues connecting to Roblox servers. (ex. no internet connection)

## Could not authenticate with Roblox (2)

This error is when the program fails to get your authentication ticket.

This error can generate if:

  - Your XCSRF token is invalid.
  - Your Roblox cookie is invalid.
  - Issues connecting to Roblox servers. (ex. no internet connection)

## Could not get ticket (3)

This error is when the program failed to get the `rbx-authentication-ticket` header from your authentication ticket.

This error can generate if:

  - Your authentication ticket is invalid.
  - Your XCSRF token is invalid.
  - Your Roblox cookie is invalid.
  - Issues connecting to Roblox servers. (ex. no internet connection)

## {x} requires to be 'null' to use {y} (4)

This error either occurs when there are conflicting options in `config.json`.

To solve, set one value listed to `null` in `config.json`.

## Could not fetch private server access code (5)

This error occurs when fetching a private server with `privateServerId` returns anything other than HTTP 200.

This error can generate if:

  - Your Roblox cookie is invalid.
  - No connection to Roblox's servers.

### No private server could be found under the game, defaulting to public servers

This warning is saying that the `privateServerId` under the game ID could not be found.

Check that the private server ID still exists and that you have access to it.

## Preset 'preset' has no value, cannot continue (6)

This error occurs if the selected preset does not exist, or is completely empty of the needed values.

This can also occur with the `default` preset if the conditions above are met.

See [Adding a Preset](https://github.com/Ev11nroo/roblox-cmd-launcher/wiki/Installation#adding-a-preset) for more information to add a preset.