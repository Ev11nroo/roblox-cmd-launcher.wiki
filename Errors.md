# Errors

Anything that can go wrong that gets caught, hopefully

Check [status.roblox.com](https://status.roblox.com) to see if Roblox is at fault first.

## XCSRF Token could not be grabbed (1)

This error occurs when the program fails to get your CSRF token.

> [!NOTE]
> An XCSRF token is essentially a "second token" alongside your Roblox cookie. It's there for security purposes, but that's all that is needed to know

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

## Failed to complete request (7)

This error occurs when the `fetch()` method fails in someway.

This can occur when there is internet problems.

## Could not fetch private server info from link code (8)

This error occurs when using `linkCode` and the request fails.

Check if Roblox servers are working properly.

## Could not fetch accessCode from privateServerLinkCode (9)

This errors occurs if the `accessCode` from `privateServerLinkCode` does not exist.

This may happen because of an invalid cookie, or a change to the request content.

## Not used (10)

## Failed getting quick login token (11)

This occurs when requesting for a quick login token fails for whatever reason

Check if Roblox's servers are down, and that your internet connection is stable.

## Login request timed out, please try again (12)

This occurs when the quick login token times out by Roblox. Redo your login attempt with `node index.js login`

## Failed getting quick login status (13)

This occurs when checking the quick login token fails.

Check your internet connection and Roblox's servers.

## Failed to login (14)

This occurs when trying to login from the quick login token.

Check Roblox's servers. It could be a bug in the program as well.

## No cookie found during login request (15)

This occurs when the login was successful, but there was no cookie returned.

You should report this as a bug.