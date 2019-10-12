Manage [tunnels](Tunnels).

# Subcommands

If no subcommand is provided, the default behaviour is `list`.

## `list`

List active tunnels in a tabular view.

## `open <connection> [<port>]`

### Arguments

 - `<connection>`: a valid Connection
 - `<port>`: an integer between 0 and 65535

Open a tunnel using `<connection>` as an output, and creates a SOCKS proxy on local port `<port>`. If no port is specified, a random available port is used.

## `close <port>`

### Arguments

 - `<port>`: an integer between 0 and 65535

Close the tunnel listening on local port `<port>`.
