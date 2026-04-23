# Activity 10 Graphs

## 1. Create a theoretical graph using a pen and paper OR electronically.
  
<img width="331" height="185" alt="image" src="https://github.com/user-attachments/assets/9e72d9e0-97c9-4de8-99de-92a40701a14d" />

  Here is the graph I decidied to use. To simplify the implementation I will map the vertices to int values. A = 0, B = 1, C = 2, D = 3, E = 4, F = 5.
  
 Here is a list of adjacency:

 A: B, C

 B: A, C, D

 C: A, B, E

 D: B, F

 E: C, F

 F: D, E
 
  ## 2. Implement the graph created in step 1 and apply breadth and depth-first search algorithms using C++.
  
``` C++
#include <iostream>
#include <vector>
#include <queue>
#include <stack>
#include <unordered_set>

/*
 *Graph class, each vertex stores a list of its neighboring vertices
 */

class Graph {
private:
    int V; //num of vertices in the graph
    std::vector<std::vector<int>> adj; // adjacency list
public:
    Graph(int vertices) {
        V = vertices;   //init Vertices
        adj.resize(V); // init adj
    }
    /*
     *Adds and undirected edge between vertex v and w
     *we add both connections
     */
    void addEdge(int v, int w) {
        adj[v].push_back(w); // adds w to v's list
        adj[w].push_back(v); // ^ vice versa
    }
    /*
     * Breadth-First Search implementation
     *  explores graph by each level
     */
    void BFS(int startV) {
        std::queue<int> frontierQueue; // Queue for traversal
        std::unordered_set<int> discoveredSet; // set to track visited nodes

        // Initalize
        frontierQueue.push(startV);
        discoveredSet.insert(startV);

        std::cout << "BFS traversal: ";

        while (!frontierQueue.empty()) {
            //dequeue a vertex
            int currentV = frontierQueue.front();
            frontierQueue.pop();

            //visit the vertex (we'll print it)
            std::cout << currentV << " ";

            //explore the adjacent vertices

            for (int adjV: adj[currentV]) {
            /*
             if the neighbor has not been discovered, add it to the queue and mark
             as discovered
            */
                if (discoveredSet.find(adjV) == discoveredSet.end()) {
                    frontierQueue.push(adjV);
                    discoveredSet.insert(adjV);
                }
            }

        }
        //finish printing traversal
        std::cout << std::endl;
    }

    /*
     *Depth-First Search
     *  - explore deep as possible before back tracking
     */

    void DFS(int startV) {
        std::stack<int> s; // stack for traversal
        std::unordered_set<int> visitedSet; // tracks visited nodes

        // push the starting vertex onto the stack
        s.push(startV);

        std::cout << "DFS traversal: ";

        // continue till the stack is empty

        while (!s.empty()) {

            //pop the top vertex
            int currentV = s.top();
            s.pop();

            /*
             *  only process the vertex if it has not been visited
             */

            if (visitedSet.find(currentV) == visitedSet.end()) {
                std::cout << currentV << " "; // visit the vertex (print it)
                visitedSet.insert(currentV); // mark the vertex as visisted

                for (int adjV: adj[currentV]) {
                    s.push(adjV);
                }
            }
        }
        std::cout << std::endl;

    }

};

int main() {
    /*
    * Vertex mapping:
    A = 0
    B = 1
    C = 2
    D = 3
    E = 4
    F = 5
    */
    // implement graph 6, vertices and following edges
    Graph g(6);
    g.addEdge(0, 1); // A-B
    g.addEdge(0, 2);   //A-C
    g.addEdge(1, 2);   //B-C
    g.addEdge(1,3); // B-D
    g.addEdge(2,4); //C-E
    g.addEdge(3,5); //D-F
    g.addEdge(4,5); //E-F
    g.BFS(0); // starting at A
    g.DFS(0); // starting at A

    return 0;
}


```

<img width="563" height="124" alt="image" src="https://github.com/user-attachments/assets/3e6ddbfe-0074-4d03-82ee-2c0573563b4a" />


## 3. Compare both search algorithms in the context of Big O notations.
  Both BFS and DFS require tracking visted nodes in order to not get stuck in infinite loops. BFS explores nodes level by level while a DFS uses a stack to explore as deep as possible before backtracking. Both algorithms have a time complexity of O(V +E) because each vertex and edge is processed at most one time. BFS is good for shortest path problems in unweighted graphs where as DFS is good for exploring structure especially ones that may cycle a lot.
