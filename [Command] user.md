Manage [user objects]([Object]-User).

# Subcommands

If no subcommand is provided, the default behaviour is `list`.

## `list`

List users in workspace in a tabular view.

## `add <name>`

### Arguments

 - `<name>`: a string

Add user `<name>` to the workspace.

## `delete <name>`

### Arguments

 - `<name>`: an existing user name.

Delete the User object from the workspace, and recursively delete any [Connection]([Object]-Connection) using this user.
