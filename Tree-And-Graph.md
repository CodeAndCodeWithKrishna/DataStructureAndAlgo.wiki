1. DFS
a) top to bottom if any logic needed then we use preOrder.
    [Path Sum](https://leetcode.com/problems/path-sum/)
    because when we will at leaf we need total till leaf at that time base case will hit to return we need to check at their.
b) bottom to top if any logic needed then we use postOrder.
   1. [maximum-depth-of-binary-tree](https://leetcode.com/problems/maximum-depth-of-binary-tree/)
   we will use post traversal beacause from leaf to root node we need count, and after that we need to return max one.
   we can use pre order also but it's tds as compare to post order.
   2. slight change but thing is same:
      https://leetcode.com/problems/count-good-nodes-in-binary-tree/submissions/897417702/
2. BFS