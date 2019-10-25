The Path object is used to represent the "reachability" of an [Endpoint]([Object]-Endpoint) from a [Host]([Object]-Host).

Defined in `src/path.py`.

This means that if, from a given source Host, one can reach the destination Endpoint. This allows BabooSSH to create the graph of discovered [Hosts]([Object]-Host) and [Endpoints]([Object]-Endpoint), and also to compute the shortest path to a targeted Host or Endpoint.

All endpoints reachable directly from the computer running BabooSSH have a path with `src` set to `None` (printed as `Local`).

# Attributes

 - `id`: a unique numerical identificator. Available only when the path in saved in the database, else `None`.
 - `src`: the path's [Host]([Object]-Host) source
 - `dst`: the path's [Endpoint]([Object]-Endpoint) destination

# Methods

## Class methods

 - `Path.findAll()`: Get a `list` containing all saved Paths.
 - `Path.findAllWorking()`: Get a `list` containing all saved Paths with a working [Connection]([Object]-Connection) saved.
 - `Path.find(<id>)`: Get the `Path` with the id `<id>`, return `None` if none.
 - `Path.findByDst(<dst>)`: Get a list of all paths with `<dst>` as a destination.
 - `Path.hasDirectPath(<dst>)`: Return `True` if `<dst>` is reachable from the computer running BabooSSH (`Local`), `False` otherwise.
 - `Path.getAdjacencyList()`: Build and return a simplified [adjacency matrix](https://en.wikipedia.org/wiki/Adjacency_matrix) for shortest path computation. See below for details on path computation.
 - `Path.easyPath(src,dst)`: Return a `list` of [Host]([Object]-Host) IDs making a chain of pivots from `<src>` to `<dst>`.
 - `Path.getPath(src,dst)`: Return a `list` of Paths chained from `<src>` to `<dst>`.


## Instance methods

 - `path.__init__(<src>,<dst>)`: Create a Path object with the source Host `<src>` and the destination Endpoint `<dst>`. Retrieve other information from database if existing.
 - `path.save()`: Saves the Path in the database, update if it already exists or insert and set its new `id` else.

## Path computation

*Note : this part is meant for people willing to have a look at the code and tweak it. If you simply want to use BabooSSH, you should not need it. If you must, grab a cup of tea, my explanation might be a bumpy ride...*

### Adjacency list

Due to the way paths are stored (and in order to make things easier), the adjacency list returned by `getAdjacencyList` is not a real adjacency matrix but a dictionary of lists, with a host ID as the dictionary keys and a list of the reachable endpoints ID as the value.

Given the following workspace :

```
Hosts :
 %1 : ssh1
 %2 : ssh2
 %3 : ssh3
 %4 : ssh4
 %5 : ssh5

Endpoints :
 #1 : 10.0.1.101:22 (Host %1)
 #2 : 10.0.1.102:22 (Host %2)
 #3 : 10.0.1.103:22 (Host %3)
 #4 : 10.0.2.102:22 (Host %2)
 #5 : 10.0.2.104:22 (Host %4)
 #6 : 10.0.3.105:22 (Host %5)
 #7 : 10.0.3.103:22 (Host %3)

Paths : (%O is Local)
src Host	dst Endpoint
	%0	 ->		#1
	%0	 ->		#2
	%0	 ->		#3
	%1	 -> 	#4
	%1	 -> 	#5
	%4	 -> 	#6
	%6	 -> 	#7
```

The adjacency list generated will be :

```
adj[0] = [1,2,3]
adj[1] = [4,5]
adj[4] = [6]
adj[6] = [7]
```

### Path finding

From the adjacency list, the `easyPath` method will compute every possible paths from its parameter `src`, in a breadth first fashion, and stop once the destination `dst` is reached, ensuring the shortest (or at least one-of-the-equally-shortest) path have been discovered. If the whole matrix was processed without finding the destination, this means there is no path.

The `easyPath` method uses the adjacency list `adj`, and the lists `queue` and `done`.

`queue` is a list of lists, storing every possible chains of endpoints from `src`.
`done` is a list of Hosts IDs, storing every Host which has already been processed to prevents loops (breadth-first insuring that if it was already processed, previous processing was at least as short as current iteration).

Example run with the adjacency list above : trying to find a path from Local (`%0`) to `10.0.3.105:22` (`#6`, which belongs to Host `%5`):

```
Init : 
  queue : [ [%0] ]
  done : []

===

  working on first element of queue:
  	road = queue.pop() : [%0]
	queue : []
	
	building every possible paths from host %0 (the last hop of the road), and adding them to the queue :
	  [%0,%1]
	  [%0,%2]
	  [%0,%3]
	  queue : [ [%0,%1], [%0,%2], [%0,%3] ]
	
	Host %0 has been processed, adding it to done to prevent loops :
	  done : [%0]

===

  working on first element of queue:
  	road = queue.pop() : [%0,%1]
	queue : [ [%0,%2], [%0,%3] ]

	building every possible paths from host %1 (the last hop of the road), and adding them to the queue :
	  [%0,%1,%2]
	  [%0,%1,%4]
	  queue : [ [%0,%2], [%0,%3], [%0,%1,%2], [%0,%1,%4] ]
	
	Host %1 has been processed, adding it to done to prevent loops : 
	  done : [%0, %1]

===

  working on first element of queue:
  	road = queue.pop() : [%0,%2]
	queue : [ [%0,%3], [%0,%1,%2], [%0,%1,%4] ]

	building every possible paths from host %2 (the last hop of the road), and adding them to the queue :
	  nothing
	  queue : [ [%0,%3], [%0,%1,%2], [%0,%1,%4] ]
	
	host %2 has been processed, adding it to done to prevent loops : 
	  done : [%0, %1, %2]
	
===

  working on first element of queue:
  	road = queue.pop() : [%0,%3]
	queue : [ [%0,%1,%2], [%0,%1,%4] ]

	building every possible paths from host %3 (the last hop of the road), and adding them to the queue :
	  nothing
	  queue : [ [%0,%1,%2], [%0,%1,%4] ]
	
	host %3 has been processed, adding it to done to prevent loops : 
	  done : [%0, %1, %2, %3]
	
===

  working on first element of queue:
  	road = queue.pop() : [%0,%1,%2]
	queue : [ [%0,%1,%4] ]

	Host %2 (the last hop of the road) is in done : there is a loop, skipping this iteration
	  queue : [ [%0,%1,%4] ]
	
===

  working on first element of queue:
  	road = queue.pop() : [%0,%1,%4]
	queue : [ ]

	building every possible paths from host %4 (the last hop of the road), and adding them to the queue :
	  [%0,%1,%4,%5]
	  The destination has been reached, return current road

Final path is :
Local -> ssh1 -> ssh4 -> ssh5
```
