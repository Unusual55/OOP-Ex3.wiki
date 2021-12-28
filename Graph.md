This class represent the directed weighted graph data structure, G = (V, E) where G is graph object, V is the
vertices, we implemented it as dictionary where the key of the node is the key, and it's value is the Node object
that contain both it's key and it's 3 dimensional position.

E is the Edges, we implemented it in two different stages:

1. The out edges. by definition, out edge is an edge e=(u, v) the edge is starting from u and end in v, then we can say e is an out edge of u.
we created a dictionary where the key is the key of the source node to another dictionary where the key is the
key of the destination node and the value is the Edge object.

2. The in edges. by definition, in edge is an edge e=(u, v) the edge is ending in v and starting from u, then we can say e is an in edge of v. we created a dictionary where the key is the key of the destination node and the value is an ReversedEdgesSet, a custom set which we created in order to keep the keys of the source nodes who have out edges to the destination node.

As we said in the documentation of the ReversedEdgesSet class, we decided to implement it that way in order
to reduce the time complexity of any search, add or remove from the set to O(1), to reduce the space complexity by keeping only the keys of the nodes instead of the edges, and of course prevent any case of duplicate edges in the graph.

***
The following is a screenshot of the graph described in A5.json:

![Graph Image A5.json](https://github.com/Unusual55/OOP-Ex3/blob/main/media/A5.png)

