Welcome to the Algorithm wiki!

BFS(Breadth First Search)广度优先：visit all node and only visit each node for one time.
Stack is suitable for BFS.

def BFS(graph, start, end):

    queue = [];
    queue.append([start]);
    visited.add(start);
    while queue:
          node = queue.pop();
          visited.add(node);
          process(node);
          nodes = generated_related_nodes(node);
          queue.push(nodes);
          #other processing work

总结java里的stack实现