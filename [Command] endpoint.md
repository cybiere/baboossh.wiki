Manage [endpoint objects]([Object]-Endpoint).

# Subcommands

If no subcommand is provided, the default behaviour is `list`.

## `list`

List endpoints in workspace in a tabular view.

## `add <ip> [<port>]`

### Arguments

 - `<ip>`: a valid IPv4 or IPv6 IP address.
 - `<port>`: an integer between 0 and 65535.

Add endpoint `<ip>:<port>` to the workspace. If port is not specified, default value is 22.
