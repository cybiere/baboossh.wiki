The Endpoint object is used to represent a SSH endpoint

Defined in `src/endpoint.py`.

# Attributes

 - `id`: a unique numerical identificator. Available only when the endpoint in saved in the database, else `None`.
 - `ip`: the endpoint's IP address
 - `port`: the endpoint's listenning port
 - `host`: the endpoint's [Host]([Object]-Host)

# Methods

## Class methods

 - `Endpoint.findAll()`: Get a `list` containing all saved Endpoints.
 - `Endpoint.findAllWorking()`: Get a `list` containing all saved Endpoints with a working [Connection]([Object]-Connection) saved.
 - `Endpoint.find(<id>)`: Get the `Endpoint` with the id `<id>`, return `None` if none.
 - `Endpoint.findByIpPort(<endpointStr>)`: Split the `<endpointStr>` as `<ip>:<port>`, and get the `Endpoint` with the IP `<ip>` and port `<port>`, return `None` if none.

## Instance methods

 - `endpoint.__init__(<ip>,<port>)`: Create a Endpoint object with the IP `<ip>` and port `<port>`. Retrieve other information from database if existing.
 - `endpoint.save()`: Saves the Endpoint in the database, update if it already exists or insert and set its new `id` else.
 - `endpoint.getConnection(<working=True>)`: Find a (working if `<working>` is `True`) connection to the endpoint.

