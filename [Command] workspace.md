Manage [workspaces]([Object]-Workspace).

# Subcommands

If no subcommand is provided, the default behaviour is `list`.

## `list`

List existing workspaces. Current workspace is shown between brackets.

## `use <name>`

### Arguments

 - `<name>`: a string

Close current workspace and open `<name>` workspace if it exists.

## `add <name>`

### Arguments

 - `<name>`: a string which constitues a valid folder name.

Create new workspace `<name>` if not exists and set it as current workspace.

## `delete <name>`

### Arguments

 - `<name>`: an existing workspace name

Delete workspace `<name>`.
