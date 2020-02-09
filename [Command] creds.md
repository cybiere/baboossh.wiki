Manage [Creds objects]([Object]-Creds).

# Subcommands

If no subcommand is provided, the default behaviour is `list`.

## `list`

List credentials in workspace in a tabular view.

## `types`

List available [credentials types]([Extensions]-auth).

## `add <type> [<values>...]`

### Arguments

 - `<type>`: a [credentials type]([Extensions]-auth)
 - `[<values>...]`: depending on the credentials types.

Add creds to workspace using `<type>` credentials type and provided `<values>...`.

## `show <id>`

### Arguments

 - `<id>`: a Creds object ID.

Show the detail of a Creds object.

## `edit <id>`

### Arguments

 - `<id>`: a Creds object ID.

Edit the Creds object, depending on the credentials type.

## `delete <id>`

### Arguments

 - `<id>`: a Creds object ID.

Delete the Creds object, and recursively delete any [Connection]([Object]-Connection) using these creds.
