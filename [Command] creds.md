Manage [Creds objects]([Object]-Creds).

# Subcommands

If no subcommand is provided, the default behaviour is `list`.

## `list`

List credentials in workspace in a tabular view.

## `types`

List available [credentials types](Credentials-types).

## `add <type> [<values>...]`

### Arguments

 - `<type>`: a [credentials type](Credentials-types)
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
