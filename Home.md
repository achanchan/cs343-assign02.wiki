Welcome to the cs343-assign02 wiki!

Contributors: Amy Chan, Jannitta Yao, Julia Bowers

`List the set of data structures that you use at each peer:`

Each peer uses: 
* Hashtables
* Vector

`What is the type of the data structure?`
* Hashtable<String, FileSharingInterface> `neighbors`
* Hashtable<String, String> `request_record`
* Vector<String> `filenames`

`What is its purpose?`
* The `neighbors` Hashtable is used to reference the FileSharingInterface of all of the neighbors of a peer. For each peer, the keys are the IPs of the neighbors, and the values are the FileSharingInterfaces of the stub associated with the neighbor. 
* The `request_record` Hashtable is used to keep track of the neighboring node that sent a query to the current node. The keys are the queried filenames, and the values are the neighbor IPs. 
* The `filenames` Vector is used to store the filenames at each peer. 

`How often is it accessed?`
* `neighbors` is accessed 6 times 
* `request_record` is accessed 4 times 
* `filenames` is accessed 3 times

`What is the worst case and best case of this system based on your implementation?`

Worst case: The current node (A for example) sends a query looking for a file that node E has. A has two neighbors, B and C, and so will send two queries. Query 1 will travel A -> B -> D -> E, and Query 2 will travel A -> C -> D -> E. E will receive both queries and send back two query responses, both of which will arrive at A. The find will have thus traversed every node in the graph. 

Best case: The current node only has one neighbor and the neighboring node has the file that the current node is looking for, so the query would only have to travel a distance of one node before it got a query response.

`How many Query messages would be sent in the worst case of this system?`

6 Queries

`How many Query messages would be sent in the best case of this system?`

1 Query

`How many QueryResponse messages would be sent in the worst case of this system?`

6 QueryResponses.

`How many QueryResponse messages would be sent in the best case of this system?`

1 QueryResponse.
