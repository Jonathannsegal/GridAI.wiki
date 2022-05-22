# Neo4j endpoints
## AddNode: (post)
Input: 
* name: a name/nodeId for the node created
## GetNodes: (get)
Output:
* The value stored in NodeId for every node
## getCoords: (get)
Output:
* The nodeId, longitude, and latitude of every node in the database
## uploadFile: (post)
Input:
* URL: the url of a web-hosted csv to be uploaded to the datatbase. CSV must have headers and columns corresponding to busID, longitude, and latitude
## uploadFileConnections: (post)
Input:
* File: a csv file that contains data on the connections between nodes. Must follow format of linesunder.dss
## getConnections: (get)
Output:
* Returns the latitude and longitude of both nodes used within a connection for the purpose of mapping connections on frontend.
## addTypes: (post)
Input:
* File: a csv file that contains the busID of all nodes. Pulls types from the id and adds it to the appropriate nodes.
## getNodesByType: (get)
Input:
* type: node type to search for, (eg "swi")

Output:
* The id, latitude, longitude, and type of all nodes with type from input
## getAllNodeTypes: (get)
Output:
* Every different type stored in type property of nodes
## getNodesConnectedByID: (get)
Input: 
* id: nodeID to search for

Output:
* The ID, longitude, latitude, and type of every node connected to node with id given in input 