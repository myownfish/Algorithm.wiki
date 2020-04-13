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

双向广度优先搜索：
一边从 beginWord 开始，另一边从 endWord 开始。我们每次从两边各扩展一个节点，当发现某一时刻两边都访问了某一顶点时就停止搜索。这就是双向广度优先搜索，它可以可观地减少搜索空间大小，从而降低时间和空间复杂度。

总结java里的stack实现