Test if an endpoint is reachable using stored paths or provided gateway, and list supported authentication methods if reachable.

# Syntax

`scan [-g|--gateway <gateway>] [<endpoint>]`

## Arguments

 - `<gateway>`: An [Endpoint]([Object]-Endpoint) to scan.
 - `<gateway>`: An [Endpoint]([Object]-Endpoint) to use as gateway.

## Options

 - `-g|--gateway <gateway>`: force the use of `<gateway>` as the gateway to connect (instead of automatically calculated path)

If `<endpoint>` is provided, test if it is reachable, eventually forcing specified `<gateway>`.

If `<endpoint>` is not provided, use the current [workspace options]([Object]-Workspace) to determine which [Endpoint]([Object]-Endpoint) to scan. If it is not set, try every endpoint in the workspace.

After completion, information will be added to endpoint list : endpoints will be flagged as `scanned`, and `reachable` or not. If reachable, a list of supported authentication methods will be saved, and a path using provided `<gateway>` will be added if none exists.

