Manage [host objects]([Object]-Host).

# Subcommands

If no subcommand is provided, the default behaviour is `list`.

## `list`

List hosts in workspace and their endpoints in a tabular view.

## `delete <host>`

### Arguments

 - `<host>`: a Host object name.

Delete the Host object, and recursively delete any [Path]([Object]-Path) from this Host.
