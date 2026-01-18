栈，队列，堆：
c.isdignit()/c.isalpha()判断是否为数字/字母  列表元素拆出："".join(list)
队列：deque. from collections import deque :  appendleft/popleft
heap(默认小顶堆)：from typing import List   import heapq
heapq.heappush(heap, x) heapq.heappop(x)  dic.items()字典解包
```
dic = {"a": 1, "b": 2}
for key, value in dic.items():
    print(key, value)  # 输出：a 1；b 2
```
二分搜查：左闭右闭——（len（num）-1，left < right )如果不包含右区间则不减1且有等于
return left是第一个大于target的值
并查集:
```
class UnionFind:
    def __init__(self, size):
        # 父节点数组，parent[i] = i表示根节点
        self.parent = list(range(size))
        # 按秩合并，记录树的高度
        self.rank = [0] * size
    
    # 查找根节点（带路径压缩）
    def find(self, x):
        # 递归查找根节点，并将路径上节点直接指向根
        if self.parent[x] != x:
            self.parent[x] = self.find(self.parent[x])
        return self.parent[x]
    
    # 合并两个集合（按秩合并）
    def union(self, x, y):
        x_root = self.find(x)
        y_root = self.find(y)
        # 同一集合，无需合并
        if x_root == y_root:
            return
        # 秩小的树合并到秩大的树上
        if self.rank[x_root] < self.rank[y_root]:
            self.parent[x_root] = y_root
        else:
            self.parent[y_root] = x_root
            # 秩相等时，合并后秩+1
            if self.rank[x_root] == self.rank[y_root]:
                self.rank[x_root] += 1
``````
滑动窗口遍历right，符合while条件时给left+1
defaultdict(int) 计数
双指针问题同理（田忌赛马可以用双指针）

二分查找

```
if lo < 0:
     raise ValueError('lo must be non-negative')
 if hi is None:
     hi = len(a)
 # Note, the comparison uses "<" to match the
 # __lt__() logic in list.sort() and in heapq.
 if key is None:
     while lo < hi:
         mid = (lo + hi) // 2
         if a[mid] < x:
             lo = mid + 1
         else:
             hi = mid
 else:
     while lo < hi:
         mid = (lo + hi) // 2
         if key(a[mid]) < x:
             lo = mid + 1
         else:
             hi = mid
 return lo

# 二分查找函数
def binary_search(arr, target):
 index = bisect_left(arr, target)
 if index != len(arr) and arr[index] == target:
     return index  # 返回目标值的索引
 else:
     return -1  # 如果未找到目标值，返回 -1
```
不定行输入
import sys
input = sys.stdin.read
data = input().split()  # 读入所有数据并分割为列表
import sys 
def solve(): 
for line in sys.stdin: 
n, m = map(int, line.strip().split()) 

dfs/bfs
dfs如果想要耗时减少不得到tle，则需要进行剪枝
在path的复制时注意浅拷贝问题
网格回溯：
 visited = [[False for _ in range(m)] for _ in range(n)] 
 访问过标记成true，然后回溯成false

 
 dp：
1.确定dp的概念/含义
2.写出状态转移方程
3.初始化
4.确定便利顺序
5.打印数组
kande算法：空间优化，不必用数组储存所有结果，解决最大子数组和问题（滚动数组）

完全背包
若问题是「求最大 / 最小价值」（如基础 01 / 完全背包）：顺序不影响结果（仅影响状态更新时机）；
若问题是「求方案数 / 组合数 / 排列数」：顺序直接决定结果（物品先遍历 = 组合数，容量先遍历 = 排列数）。

回溯可以考虑减枝来提高效率