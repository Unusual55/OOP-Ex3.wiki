# Shortest Path

The function get two function which represent two vertices in the graph which we would like to calculate and return the shortest distance and the shortest path between them.

Using Dijkstra algorithm which we implemented using Priority Queue we get two dictionaries, the first contains the distance to any other vertex in the graph and the second contain the previous node of every node.
Using support function and the second dictionary we can restore the path.

Time Complexity: O(|E|+|V|log|V|+|V|) ~ O(|E|+|V|log|V|) where E is the number of edges in the graph and V is the number of nodes

GUI output for Shortest Path on the graph [A5.json](https://github.com/Unusual55/OOP-Ex3/blob/main/data/A5.json) where node 12 is the source and 24 is the destination: (The orange edges is the path)
![Shortest Path on A5](https://github.com/Unusual55/OOP-Ex3/blob/main/media/A5_SHORTESTPATH_12%2C24.png)

# Centre

Max shortest path: The longest path among all of the shortest paths of vertex v. -> M_i, where i is the index of the node.
Let M be a set of Max shortest paths of every vertex in the graph.

Assuming k is the key of the centre node, then for each m in M M_k<m.
In this case we can say that k is the centre node, since it's max shortest path is the minimal among all of the vertices in the graph.
The function using Dijkstra algorithm calculate all of the shortest path to all of the vertices and check which node has the minimal max shortest path.

Time Complexity: O(|V|*(|E| +|V|log|V|)) where V is the number of vertices and E is the number of edges

GUI output for Centre on the graph [A5.json](https://github.com/Unusual55/OOP-Ex3/blob/main/data/A5.json): (The green node is the centre)
![Centre on A5](https://github.com/Unusual55/OOP-Ex3/blob/main/media/A5_CENTER_40.png)

# TSP
This function get a list of nodes which represent vertices we have to visit.
This implementation have 3 parts:
1. Setup dijkstree for each node:
The function will run Dijkstra on a node from the list, and get data as output.
The function will use TSP_space_saver function who will remove any unnecessary values from the distance
dictionary in data in order to reduce the space complexity.
The function will add data to dijkstree where the key is the key of the node and data is the value
2. Greedy TSP for each node:
The function will loop through the list of nodes.
for each node the function will call a support function easy_tsp_v3 who will calculate a path and distance
that start from the node using greedy approach. Since we already calculate the distances and paths, we can
use them to calculate the path and the distance.
3. Compare and Keep:
Each iteration we will get a the path and the distance from easy_tsp_v3, The function will check if the
distance we got is smaller than the one we already have, and if it is, we will set it as the minimal, and
set the path as the best path.

Time Complexity: O(k^2(|E|+|V|log|V|)+k^3)

GUI output for TSP on the graph [A5.json](https://github.com/Unusual55/OOP-Ex3/blob/main/data/A5.json) for the input: 2, 39, 22, 5, 4, 24, 35, 46, 3, 10, 1, 9 (The green edges is the path):
![TSP on A5](https://github.com/Unusual55/OOP-Ex3/blob/main/media/A5_TSP_2%2C39%2C22%2C5%2C4%2C24%2C35%2C46%2C3%2C10%2C1%2C9.png)
