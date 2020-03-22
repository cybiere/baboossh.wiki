The Connection object is used to represent a triplet [Endpoint]([Object]-Endpoint), [User]([Object]-User) and [Creds]([Object-Creds]), as used for a classic SSH connection.

Defined in `src/connection.py`.

# Connection string

In the interface, a command can be represented with a string using the syntax :

`<user>:<credsId>@<ip>:<port>`

# Attributes

 - `id`: a unique numerical identificator. Available only when the connection in saved in the database, else `None`.
 - `endpoint`: the targetted [Endpoint]([Object]-Endpoint).
 - `user`: the [User]([Object]-User) to connect as.
 - `cred`: the [Creds]([Object]-Creds) to authentify with.
 - `tested`: a boolean indicating whether a [connect]([Command]-connect) was attempted with these values.
 - `working`: a boolean indicating whether connection was successful with these values.
 - `root`: a boolean indicating whether the `user` has root on targetted `endpoint`. (Not implemented yet)

# Methods

## Class methods

 - `Connection.findAll()`: Get a `list` containing all saved Connections.
 - `Connection.find(<id>)`: Get the `Connection` with the id `<id>`, return `None` if none.
 - `Connection.findBy{Endpoint,User,Creds}(<obj>)`: Get a `list` of all connections using the object `<obj>`, being a Endpoint, a User or Creds.
 - `Connection.findTested()`: Get a `list` of `Connection`s  with tested set as `True`.
 - `Connection.findWorking()`: Get a `list` of `Connection`s  with working set as `True`.
 - `Connection.findWorkingByEndpoint(<endpoint>)`: Get the first working `Connection` to the endpoint `<endpoint>`, prioritizing those with `root` set to false.
 - `Connection.fromTarget(arg)`: Return a `Connection` build from `<arg>` string depending on its format:
   - `<user>:<creds>@<endpointIp>:<endpointPort>` : find User with name `<user>`, Creds with id `<creds>` and Endpoint `<endpointIp>:<endpointPort>`, and build a `Connection` from them.
   - `<endpointIp>:<endpointPort>`: return an working `Connection` to Endpoint `<endpointIp>:<endpointPort>` using [Endpoint]([Object]-Endpoint)'s `GetConnection()` method.
   - `<endpointIp>`: return an working `Connection` to Endpoint `<endpointIp>:23` using [Endpoint]([Object]-Endpoint)'s `GetConnection()` method.

## Instance methods

 - `connection.__init__(<endpoint>,<user>,<cred>,<brute=False>)`: Create a Connection object with attributes as passed as parameters. Retrieve other information from database if existing.
 - `connection.save()`: Save the Connection in the database, update if it already exists or insert and set its new `id` else.
 - `connection.identify(<sock>)` [ASYNC]: Identifies the endpoint after connection and create a new [Host]([Object]-Host) or attaches the endpoint to an existing Host.
 - `connection.async_openConnection(<gw=None>,<verbose=True>,<target=False>)` [ASYNC]: Open a connection to the targeted system, tunneling through socket `<gw>` if not `None`, and return resulting `socket` or `None`. Outputs the connection result if `<verbose>` or `<target>`.
 - `connection.initConnect(<gw="auto">,<verbose=False>,<target=False>)`: Return an open asyncSSH `socket` to the target or `None`, with :
 	- If `<gw>` is `None`, no gateway being provided, run `async_openConnection(gw=None)`. If a connection is established, creates a path from Local to the targeted Endpoint.
	- If `<gw>` is an open asyncSSH socket, run `async_openConnection(gw=<gw>)` to tunnel the connection through the opened gateway socket. If a connection is established, creates a path from the gateway's [Host]([Object]-Host) to the targeted Endpoint.
	- If `<gw>` is `"auto"`, find the target Endpoint's gateway using [Endpoint]([Object]-Endpoint)`.findGatewayConnection()` to use as `gateway`. If none is found, set `<gw>` to `None` and continue, else call `initConnect(gateway)`, and use returned socket as `<gw>` to continue.
 - `connection.connect(<gw="auto">,<verbose=False>,<target=False>)`: call `initConnect` with given parameters, and set Connection as `Tested`. If `initConnect` returned a socket, set Connection's `Working` to `True`, else to `False`, and return the `socket` or `None`.
 - `connection.testConnect(<gw=None>,<verbose=False>)`: call `connect`. If `None` is returned, return `False`. If a `socket` is returned, call `identify` on it then close it and return `True`.
 - `connection.run(<payload>,<wspaceFolder>,<stmt>,<gw=None>)`: call `connect`.  If `None` is returned, return `False`. If a `socket` is returned, call `async_run`, then close the socket and return `True`.
 - `connection.async_run(<sock>,<payload>,<wspaceFolder>,<stmt>)` [ASYNC]: Asynchronously call `<payload>.run()`.


