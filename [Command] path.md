Manage [path objects]([Object]-Path).

# Subcommands

If no subcommand is provided, the default behaviour is `list`.

## `list`

List paths in workspace in a tabular view.

## `add <src> <dst>`

### Arguments

 - `<src>`: an Host from the workspace or "Local"
 - `<dst>`: an Endpoint from the workspace

Create a Path fron `<src>` to `<dst>`. There is no validity check, the path is considered working.

## `get <dst>`

### Arguments

 - `<dst>`: an Endpoint or a Host from the workspace

Show the shortest Path chain from "Local" to the provided Endpoint or Host.

## `delete <src> <dst>`

### Arguments

 - `<src>`: an Host from the workspace or "Local"
 - `<dst>`: an Endpoint from the workspace

Delete a Path fron `<src>` to `<dst>` from the workspace.

## `find <dst>`

### Arguments

 - `<dst>`: an Endpoint or a Host from the workspace

Find the shortest Path chain from "Local" to the provided Endpoint or Host. This can be noisy on the network.


