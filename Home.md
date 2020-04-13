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
算法与之前描述的标准广搜方法相类似。

唯一的不同是我们从两个节点同时开始搜索，同时搜索的结束条件也有所变化。

我们现在有两个访问数组，分别记录从对应的起点是否已经访问了该节点。

如果我们发现一个节点被两个搜索同时访问，就结束搜索过程。因为我们找到了双向搜索的交点。过程如同从中间相遇而不是沿着搜索路径一直走。

双向搜索的结束条件是找到一个单词被两边搜索都访问过了。

最短变换序列的长度就是中间节点在两边的层次之和。因此，我们可以在访问数组中记录节点的层次。

总结java里的stack实现