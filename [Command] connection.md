Manage [connection objects]([Object]-Connection).

# Subcommands

If no subcommand is provided, the default behaviour is `list`.

## `list [options]`

List connections in workspace in a tabular view.

### Options

 - `working`: Show only working connections.
 - `tested`: Show only tested connections.

### Examples

 - `connection list`: List all connections in workspace
 - `connection list working`: List working connections in workspace

## `delete [<connection>]

### Arguments

 - `<connection>`: a connection string

Delete `<connection>` from the workspace. If the deleted connection is the last to a given host, all [Paths]([Object]-Path) using this host will be deleted.
