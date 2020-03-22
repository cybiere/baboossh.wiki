The Host object is used to represent a machine on the network.

Defined in `src/host.py`.

As a machine can have several network interfaces, and SSH services listenning on multiple port on each, a Host is a list of [Endpoints]([Object]-Endpoint) corresponding to the same machine, with criteria to determine if two machines are the same

The criteria used are stored in the object attributes, see below. Each of these criteria is not perfect to determine a machine unicity, but the combination of all should be sufficient to get a usable differenciation between hosts.

A host is automatically created after a successful [connect]([Command]-Connect) on an [Endpoints]([Object]-Endpoint).

# Attributes

 - `id`: a unique numerical identificator. Available only when the host in saved in the database, else `None`.
 - `name`: a string, the machine hostname as returned by the command `hostname`
 - `uname`: a string, the machine system information as returned by the command `uname -a`
 - `issue`: a string, the machine OS version as stated in `/etc/issue`
 - `machineId`: a string, the machine id as stated in `/etc/machine-id`
 - `macs`: a list of the machine's interfaces' MAC addresses

# Methods

## Class methods

 - `Host.findAll()`: Get a `list` containing all saved Hosts.
 - `Host.find(<id>)`: Get the `Host` with the id `<id>`, return `None` if none.
 - `Host.findByName(<name>)`: Get the `Host` with the name `<name>`, return `None` if none.
 - `Host.findAllNames()`: Get a `list` containing all saved Hosts names.

## Instance methods

 - `host.__init__(<name>,<uname>,<issue>,<machineId>,<macs>)`: Create a Host object with attributes as passed as parameters. Retrieve other information from database if existing.
 - `host.save()`: Save the Host in the database, update if it already exists or insert and set its new `id` else.
 - `host.getEndpoints()`: Retrieve a `list` of [Endpoints]([Object]-Endpoint) discovered for this host.
 - `host.getClosestEndpoint()`: Return the [Endpoint]([Object]-Endpoint) with the shortest [Path]([Object]-Path) from "Local".

