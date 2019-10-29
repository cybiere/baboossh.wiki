Welcome to the BabooSSH wiki!

<p align="center">
[[img/logo.png]]
</p>

Here is the documentation about the tool, its features, commands, and objects.

> Please note this documentation is a work in progress. Expect some broken links and future changes.

# Install

You must have Python 3 and pip3 installed.

To install BabooSSH, simply clone its repository, then install its requirements :

```
git clone https://github.com/cybiere/BabooSSH.git baboossh
cd baboossh
pip3 install .
```

You can now run BabooSSH with `baboossh` command.

# Quick help

From BabooSSH interface, use `help <command>` to get a quick help for any command. See [help detail]([Command]-help).

# Getting started

Start baboosh by running `baboossh.py`. At first run, it will create a `.baboossh` directory in your home directory, and a default workspace.

You are now in front of BabooSSH prompt, which indicates the current workspace.

<p align="center">
[[img/home-quickstart-01-launch.png]]
</p>

Start by adding a [User]([Object]-User), its [Creds]([Object]-Creds) and an [Endpoint]([Object]-Endpoint):

<p align="center">
[[img/home-quickstart-02-add.png]]
</p>

Then [set]([Command]-set) these objects as [active options]([Object]-Workspace). Notice how the prompt changes to indicate current active options:<

<p align="center">
[[img/home-quickstart-03-set.png]]
</p>

And [connect]([Command]-connect) to check if supplied credentials are valid.

<p align="center">
[[img/home-quickstart-04-connect-fail.png]]
</p>

If they are not valid, add new Users and Creds, set them as active and connect with them:

<p align="center">
[[img/home-quickstart-05-connect.png]]
</p>

Once valid, a [connection]([Object]-Connection) with the flag `Working` will be available:

<p align="center">
[[img/home-quickstart-06-connection-list.png]]
</p>

Set a [payload]([Extensions]-payload) and its parameters and run it:

<p align="center">
[[img/home-quickstart-07-set-payload-run.png]]
</p>

Use payload [gather]([Payload]-gather) to gather information about other users, credentials and endpoints in the network:

<p align="center">
[[img/home-quickstart-08-gather.png]]
</p>

Set newly discovered targets as active and try to connect:

<p align="center">
[[img/home-quickstart-09-massconnect.png]]
</p>

# Commands

 - [connection]([Command]-connection)
 - [connect]([Command]-connect)
 - [creds]([Command]-creds)
 - [endpoint]([Command]-endpoint)
 - [exit]([Command]-exit)
 - [export]([Command]-export)
 - [help]([Command]-help)
 - [host]([Command]-host)
 - [import]([Command]-import)
 - [path]([Command]-path)
 - [payload]([Command]-payload)
 - [run]([Command]-run)
 - [set]([Command]-set)
 - [shell]([Command]-shell)
 - [tunnel]([Command]-tunnel)
 - [user]([Command]-user)
 - [payload]([Command]-workspace)
