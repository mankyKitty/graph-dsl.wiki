# General information

Graph-DSL is a set of types and functions for creating and navigating network graphs. It is designed for use with transcriptional regulatory relationships[^1][^2] in genes and proteins, though can be adapted to other data that uses graph-like relationships.

The main functionality of Graph-DSL is a data structure based on the zipper pattern[^3][^4][^5]. It provides a functional-compatible way of tracking the current location and moves that have been made through a graph. As an F# library, it is intended to follow functional programming principles[^6] as closely as possible.

The Zipper type used here consists of four members:

- The cursor for the current zipper location;
- A history of movement operations on the network;
- The list of prior visited locations in the network; and
- An index for the current position in the movement history.

This data structure is not identical to some of the linked examples and does not store the visited sub set of the graph itself. However, it can still be used in a functional way, with the functions that manipulate it returning a new zipper.

Since a graph is required to use the zipper, Graph-DSL also includes functions to create the vertices and edges of graphs - with the types required by the other Graph-DSL functions - and add them to a [QuikGraph](https://github.com/KeRNeLith/QuikGraph/) bidirectional graph[^7]. The latter functions for adding vertices and edges are able to be piped together.

## Scoring algorithms
To assist the user in navigating the network, as well as exploring automated navigation, there are several functions available to set edge scores. Some of these use a weighted scoring that considers verticies further away than the target vertex on that edge, up to (by default in the code) four steps away. This can allow, for example, scoring an edge highly because a large number of connections appears several steps past the initial target vertex.

Currently, this is available for scoring based on the number of outgoing connections of each vertex, and the number of times a given metadata condition is met on the vertices. These scores can be calculated using either depth first search (using a custom recursive function) and breadth first search (using QuikGraph's algorithm functions)[^8] to traverse the graph's connections.

All scoring functions operate on a deep clone of the graph, so that the existing scores on the graph are not overwritten if the new score is only needed temporarily.

# Building

To build the .NET project used for this library/program, you can either open it in Visual Studio, or use `dotnet` on the command line. This repository is built using .NET 6.0. If you do not already have it, you can install it by downloading [an installer for Windows](https://dotnet.microsoft.com/en-us/download/dotnet/6.0), or by using [a script for Linux](https://learn.microsoft.com/en-us/dotnet/core/install/linux-scripted-manual).

If you are building on the command line, use the command `dotnet build` in the repository's main directory. After successfully building the project, `dotnet test` can be used to run the unit tests for loading in data and navigating a graph with the zipper, or `dotnet run` for starting the basic server (detailed further below). The unit tests also include console output, so `--logger "console;verbosity=detailed"` can be added to the test command if you wish.

The following symbols can be set in the project file before building:

- LOGGING: Produces output to the console for debugging purposes, including the time taken for some operations.
- VERBOSE: Produces additional debugging output.
- USE_DFS: Uses depth first search instead of breadth first search for score calculations in the example server.

# Suave server

For an example of how Graph-DSL can be used, the repository includes a program that runs a basic [Suave](http://suave.io/) server locally on port 8080. This creates a small example graph, including metadata, which can be interacted with using curl or another application that can send HTTP commands.

A basic HTML page with a visualisation is also available by opening the included NetworkVis.html file in a browser. This uses [vis-network](https://visjs.github.io/vis-network/docs/network/) to visualise the graph on the server and allow navigation by clicking on the vertices, as well as providing access to moving backwards and forwards in the history, and showing the current history of visited vertices.

## Routes
The valid routes for the included server are listed below. All routes that return data do so in JSON format.

- `/move`: (POST) Moves the zipper cursor depending on the JSON sent as request data. Possible commands and the required data are shown in the Commands section.
- `/getLocation`: (GET) Returns the vertex that is the current zipper cursor.
- `/getDestinations`: (GET) Returns all of the edges that are connected to the current zipper cursor.
- `/getCursorSurrounds`: (GET) Returns the current zipper cursor as well as all incoming and outgoing edges from that vertex.
- `/getMetadata`: (GET) Returns the metadata associated with the current graph. The server has to generate this or load it separately to the actual graph, as the graph only contains tags and IDs for each vertex, and a tag and score for the edges.
- `/getVertices`: (GET) Returns all vertices in the graph.
- `/getEdges`: (GET) Returns all edges in the graph.
- `/getGraph`: (GET) Returns all vertices and edgese in the graph.

## GET commands
Below are a list of routes that can be used with a GET request to retrieve information of the graph being explored using the zipper.

### Current cursor location
Returns a JSON object of the current vertex cursor.

#### Linux:
```
$curl -X GET -vvv http://localhost:8080/getLocation
```
#### Windows:
```
curl -X GET -vvv http://localhost:8080/getLocation
```

### Possible destinations from the current cursor
Returns a JSON array of objects of the current cursor's outgoing edges.

#### Linux:
```
$curl -X GET -vvv http://localhost:8080/getDestinations
```
#### Windows:
```
curl -X GET -vvv http://localhost:8080/getDestinations
```

### Current cursor surrounds
Returns a JSON object of the current vertex cursor, an array of ingoing and outgoing edges to that vertex, an array of the visited vertices in the history, and the current history index.

#### Linux:
```
$curl -X GET -vvv http://localhost:8080/getCursorSurrounds
```
#### Windows:
```
curl -X GET -vvv http://localhost:8080/getCursorSurrounds
```

### Graph metadata
Returns a JSON array of objects of the metadata of the graph.

#### Linux:
```
$curl -X GET -vvv http://localhost:8080/getMetadata
```
#### Windows:
```
curl -X GET -vvv http://localhost:8080/getMetadata
```

### Graph vertices
Returns a JSON array of objects of all the vertices in the graph.

#### Linux:
```
$curl -X GET -vvv http://localhost:8080/getVertices
```
#### Windows:
```
curl -X GET -vvv http://localhost:8080/getVertices
```

### Graph edges
Returns a JSON array of objects of all the edges in the graph.

#### Linux:
```
$curl -X GET -vvv http://localhost:8080/getEdges
```
#### Windows:
```
curl -X GET -vvv http://localhost:8080/getEdges
```

### Graph vertices and edges
Returns a JSON object with an array of all the vertices in the graph, and all the edges in the graph.

#### Linux:
```
$curl -X GET -vvv http://localhost:8080/getGraph
```
#### Windows:
```
curl -X GET -vvv http://localhost:8080/getGraph
```

## Move route POST commands
Below are a list of commands that can be used with the move route using a POST request. While these are formatted for curl (for both Linux and Windows), they can also be used in an external program as long as the correct URL is used and the required data is sent.

### ToVertex
Moves to the specified vertex if it's connected to the current location of the zipper.

#### Required move input:
- Object containing the following properties:
	- Tag: string value representing the tag of the vertex.
	- Value: integer value representing the value of the vertex.
#### Linux (example):
```
$ curl -X POST -vvv --data '{"moveOp":"ToVertex","moveInputs":{"Tag":"one","Value":1}}' http://localhost:8080/move
```
#### Windows (example):
```
curl -X POST -vvv --data {\"moveOp\":\"ToVertex\",\"moveInputs\":{\"Tag\":\"one\",\"Value\":1}} http://localhost:8080/move
```

### ForceToVertex
Moves to the specified vertex, regardless of whether the vertex is connected to the current location of the zipper.

#### Required move input:
- Object containing the following properties:
	- Tag: string value representing the tag of the vertex.
	- Value: integer value representing the value of the vertex.
#### Linux (example):
```
$ curl -X POST -vvv --data '{"moveOp":"ForceToVertex","moveInputs":{"Tag":"one","Value":1}}' http://localhost:8080/move
```
#### Windows (example):
```
curl -X POST -vvv --data {\"moveOp\":\"ForceToVertex\",\"moveInputs\":{\"Tag\":\"one\",\"Value\":1}} http://localhost:8080/move
```

### Back
Moves to the previous position in the zipper's history, if not at the start of the history. History after this point is not removed until a new command is sent (while the zipper is not at the end of the history).

#### Required move input:
- An empty array.
#### Linux:
```
$ curl -X POST -vvv --data '{"moveOp":"Back","moveInputs":[]}' http://localhost:8080/move
```
#### Windows:
```
curl -X POST -vvv --data {\"moveOp\":\"Back\",\"moveInputs\":[]} http://localhost:8080/move
```

### Forward
Moves to the next position in the zipper's history, if not at the end of the history.

#### Required move input:
- An empty array.
#### Linux:
```
$ curl -X POST -vvv --data '{"moveOp":"Forward","moveInputs":[]}' http://localhost:8080/move
```
#### Windows:
```
curl -X POST -vvv --data {\"moveOp\":\"Forward\",\"moveInputs\":[]} http://localhost:8080/move
```

### GoToHistory
Moves to the specified index in the zipper's history, if it exists. The beginning of the history is index 0.

#### Required move input:
- Integer value representing the index in the history.
#### Linux (example):
```
$ curl -X POST -vvv --data '{"moveOp":"GoToHistory","moveInputs":0}' http://localhost:8080/move
```
#### Windows (example):
```
curl -X POST -vvv --data {\"moveOp\":\"GoToHistory\",\"moveInputs\":0} http://localhost:8080/move
```

### NextMostConnected
Moves to the vertex connected to the current location of the zipper that has the most outgoing connections. Whether or not the vertex must not be in the history yet can be specified.

#### Required move input:
- Boolean value representing whether to restrict the movement to unvisited vertices.
#### Linux (example):
```
$ curl -X POST -vvv --data '{"moveOp":"NextMostConnected","moveInputs":true}' http://localhost:8080/move
```
#### Windows (example):
```
curl -X POST -vvv --data {\"moveOp\":\"NextMostConnected\",\"moveInputs\":true} http://localhost:8080/move
```

### NextHighestScore
Moves along the outgoing edge connected to the current zipper location that has the highest score value. Whether or not the vertex must not be in the history yet can be specified.

#### Required move input:
- Boolean value representing whether to restrict the movement to unvisited vertices.
#### Linux (example):
```
$ curl -X POST -vvv --data '{"moveOp":"NextHighestScore","moveInputs":true}' http://localhost:8080/move
```
#### Windows (example):
```
curl -X POST -vvv --data {\"moveOp\":\"NextHighestScore\",\"moveInputs\":true} http://localhost:8080/move
```

### MetadataSearch
Moves to the first vertex connected to the current location of the zipper whose metadata meets the specified condition.

#### Required move input:
- Object containing the following properties:
	- Property: string value representing the property of the metadata to match against.
	- Value: string value representing the term to find in the specified metadata property (is not case sensitive).
#### Linux (example):
```
$ curl -X POST -vvv --data '{"moveOp":"MetadataSearch","moveInputs":{"Property":"Synonyms","Value":"child"}}' http://localhost:8080/move
```
#### Windows (example):
```
curl -X POST -vvv --data {\"moveOp\":\"MetadataSearch\",\"moveInputs\":{\"Property\":\"Synonyms\",\"Value\":\"child\"}} http://localhost:8080/move
```

### MetadataSearchMulti (AND)
Moves to the first vertex connected to the current location of the zipper whose metadata meets all of the specified conditions.

#### Required move input:
- Object containing the following properties:
	- Operation with the string value "AND" to specify that all conditions must be true.
	- Queries: An array of objects consisting of the following properties:
		- Property: string value representing the property of the metadata to match against.
		- Value: string value representing the term to find in the specified metadata property (is not case sensitive).
#### Linux (example):
```
$ curl -X POST -vvv --data '{"moveOp":"MetadataSearchMulti","moveInputs":{"Operation":"AND","Queries":[{"Property":"Synonyms","Value":"child"},{"Property":"Name","Value":"two"}]}}' http://localhost:8080/move
```
#### Windows (example):
```
curl -X POST -vvv --data {\"moveOp\":\"MetadataSearchMulti\",\"moveInputs\":{\"Operation\":\"AND\",\"Queries\":[{\"Property\":\"Synonyms\",\"Value\":\"child\"},{\"Property\":\"Name\",\"Value\":\"two\"}]}} http://localhost:8080/
```

### MetadataSearchMulti (OR)
Moves to the first vertex connected to the current location of the zipper whose metadata meets at least one of the specified conditions.

#### Required move input:
- Object containing the following properties:
	- Operation with the string value "OR" to specify that at least one condition must be true.
	- Queries: An array of objects consisting of the following properties:
		- Property: string value representing the property of the metadata to match against.
		- Value: string value representing the term to find in the specified metadata property (is not case sensitive).
#### Linux (example):
```
$ curl -X POST -vvv --data '{"moveOp":"MetadataSearchMulti","moveInputs":{"Operation":"OR","Queries":[{"Property":"Synonyms","Value":"child"},{"Property":"Name","Value":"two"}]}}' http://localhost:8080/move
```
#### Windows (example):
```
curl -X POST -vvv --data {\"moveOp\":\"MetadataSearchMulti\",\"moveInputs\":{\"Operation\":\"OR\",\"Queries\":[{\"Property\":\"Synonyms\",\"Value\":\"child\"},{\"Property\":\"Name\",\"Value\":\"two\"}]}} http://localhost:8080/move
```

### NextHighestQueryScore
Moves along the outgoing edge connected to the current zipper location that has the highest score value, using a weighted score calculated using the specified metadata condition, with a vertex that has not yet been visted in the history.

#### Required move input:
- Object containing the following properties:
	- Property: string value representing the property of the metadata to match against.
	- Value: string value representing the term to find in the specified metadata property (is not case sensitive).
#### Linux (example):
```
$ curl -X POST -vvv --data '{"moveOp":"NextHighestQueryScore","moveInputs":{"Property":"Synonyms","Value":"child"}}' http://localhost:8080/move
```
#### Windows (example):
```
curl -X POST -vvv --data {\"moveOp\":\"NextHighestQueryScore\",\"moveInputs\":{\"Property\":\"Synonyms\",\"Value\":\"child\"}} http://localhost:8080/move
```

[^1]: [Wikipedia article on transcriptional regulation](https://en.wikipedia.org/wiki/Transcriptional_regulation)
[^2]: [PubMed Central article on transcriptional regulation](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6471904/)
[^3]: [Wikipedia article on zipper data structures](https://en.wikipedia.org/wiki/Zipper_(data_structure))
[^4]: [Wikibooks article on creating and using zippers in Haskell](https://en.wikibooks.org/wiki/Haskell/Zippers)
[^5]: [David Overton's presentation on zippers](https://www.slideshare.net/davidoverton/zippers-35110200)
[^6]: [James Robb's article on the principles of functional programming](https://dev.to/jamesrweb/principles-of-functional-programming-4b7c)
[^7]: [QuikGraph wiki paage on the BidirectionalGraph type](https://github.com/KeRNeLith/QuikGraph/wiki/BidirectionalGraph)
[^8]: [Codecademy's post on the differences between breadth first search and depth first search (on trees)](https://www.codecademy.com/article/tree-traversal)