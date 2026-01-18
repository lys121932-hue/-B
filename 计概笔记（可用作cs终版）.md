#### 数据结构
1.栈与单调栈
```python
# 1. 基础栈实现（顺序栈）
class Stack:
    def __init__(self):
        # 初始化空列表作为栈的存储容器
        self.stack = []
    
    # 入栈操作
    def push(self, x):
        self.stack.append(x)
    
    # 出栈操作，若栈空返回None
    def pop(self):
        if self.is_empty():
            return None
        return self.stack.pop()
    
    # 获取栈顶元素
    def top(self):
        if self.is_empty():
            return None
        return self.stack[-1]
    
    # 判断栈是否为空
    def is_empty(self):
        return len(self.stack) == 0

# 2. 单调递增栈（核心用于找Next Greater Element类问题）
def monotonic_stack(nums):
    n = len(nums)
    # 存储结果，默认-1（无更大元素）
    res = [-1] * n
    stack = []
    # 倒序遍历数组，便于从后往前维护栈的单调性
    for i in range(n-1, -1, -1):
        # 栈不为空且栈顶元素<=当前元素，弹出（破坏递增性）
        while stack and nums[stack[-1]] <= nums[i]:
            stack.pop()
        # 栈不为空时，栈顶元素即为当前元素的下一个更大元素
        if stack:
            res[i] = nums[stack[-1]]
        # 当前元素下标入栈，供后续元素判断
        stack.append(i)
    return res
```
2.队列 eg 约瑟夫环
```python
```python
from collections import deque

def josephus(n: int, m: int) -> int:
    # 初始化队列，存储1~n的位置（模拟n个人）
    queue = deque(range(1, n+1))
    
    # 循环淘汰，直到队列只剩1人
    while len(queue) > 1:
        # 报数1~m-1的人：出队后重新入队（继续参与报数）
        for _ in range(m-1):
            queue.append(queue.popleft())
        # 报数m的人：直接出队（淘汰）
        queue.popleft()
    
    # 返回最后存活者的位置
    return queue[0]

# 测试示例
if __name__ == "__main__":
    # 示例1：6人，报数3淘汰 → 最后存活位置是1
    print(josephus(6, 3))  # 输出1
    # 示例2：5人，报数2淘汰 → 最后存活位置是3
    print(josephus(5, 2))  # 输出3
```

3.堆（以小顶堆为例）：求第k大的元素
```python
import heapq

def findKthLargest(nums, k):
    # 初始化一个空的小顶堆
    heap = []
    for num in nums:
        # 将当前元素加入堆
        heapq.heappush(heap, num)
        # 若堆大小超过k，弹出堆顶（最小的元素），保证堆中只有前k大的元素
        if len(heap) > k:
            heapq.heappop(heap)
    # 堆顶即为第k个最大元素
    return heap[0]
```

#### 类型与技巧
4.前缀和
```python
# 1. 一维前缀和（快速求区间和）
def prefix_sum_1d(nums):
    n = len(nums)
    # pre[0] = 0，pre[1] = nums[0]，pre[i] = nums[0..i-1]的和
    pre = [0] * (n + 1)
    for i in range(1, n+1):
        # 递推公式：当前前缀和 = 上一个前缀和 + 当前元素
        pre[i] = pre[i-1] + nums[i-1]
    return pre

# 利用前缀和求区间[l, r]的和（0<=l<=r <n）
def get_range_sum(pre, l, r):
    return pre[r+1] - pre[l]

# 2. 二维前缀和（矩阵区间和）
def prefix_sum_2d(matrix):
    if not matrix or not matrix[0]:
        return []
    m, n = len(matrix), len(matrix[0])
    # pre[i][j] 表示左上角(0,0)到(i-1,j-1)的子矩阵和
    pre = [[0]*(n+1) for _ in range(m+1)]
    for i in range(1, m+1):
        row_sum = 0
        for j in range(1, n+1):
            # 行内累加，加上上方矩阵和，减去重复计算的区域
            row_sum += matrix[i-1][j-1]
            pre[i][j] = pre[i-1][j] + row_sum
    return pre
```
5.二分查找
另解：
  1. 右边界设为 `r = len(nums)`；
  2. 循环条件必须去掉等号（`l<r`），否则会越界。
```python
# 1. 基础二分查找（有序数组找目标值，返回下标，无则-1）
def binary_search(nums, target):
    # 左边界、右边界初始化
    left, right = 0, len(nums)-1
    # 循环条件：left <= right（包含所有元素）
    while left <= right:
        # 计算中间下标，避免溢出
        mid = left + (right - left) // 2
        if nums[mid] == target:
            return mid
        # 目标在左半区，移动右边界
        elif nums[mid] > target:
            right = mid - 1
        # 目标在右半区，移动左边界
        else:
            left = mid + 1
    # 未找到目标
    return -1

# 2. 二分查找左边界（找第一个>=target的元素下标）
def binary_search_left(nums, target):
    left, right = 0, len(nums)
    while left < right:
        mid = left + (right - left) // 2
        if nums[mid] >= target:
            # 目标在左半区，收缩右边界
            right = mid
        else:
            left = mid + 1
    return left
```
6.滑动窗口
```python
def length_of_longest_substring(s):
    # 哈希表存储字符最新位置
    char_map = {}
    # 左窗口边界，初始0
    left = 0
    max_len = 0
    # 右窗口边界遍历字符串
    for right in range(len(s)):
        char = s[right]
        # 字符已存在且位置>=左边界，更新左边界到重复字符的下一位
        if char in char_map and char_map[char] >= left:
            left = char_map[char] + 1
        # 更新字符最新位置
        char_map[char] = right
        # 计算当前窗口长度，更新最大值
        current_len = right - left + 1
        if current_len > max_len:
            max_len = current_len
    return max_len
```
7.并查集
```python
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
```

8.双指针
```python
# 1. 左右指针（两数之和II，有序数组）
def two_sum(nums, target):
    # 左指针在头，右指针在尾
    left, right = 0, len(nums)-1
    while left < right:
        current_sum = nums[left] + nums[right]
        if current_sum == target:
            # 返回下标（题目要求1-based）
            return [left+1, right+1]
        # 和偏小，左指针右移
        elif current_sum < target:
            left += 1
        # 和偏大，右指针左移
        else:
            right -= 1
    return []

# 2. 快慢指针（移除元素）
def remove_element(nums, val):
    # 慢指针记录有效元素位置
    slow = 0
    # 快指针遍历数组
    for fast in range(len(nums)):
        # 快指针元素不等于val，赋值给慢指针位置
        if nums[fast] != val:
            nums[slow] = nums[fast]
            slow += 1
    # 慢指针位置即为有效元素个数
    return slow
```
small tips：哈希表的快速实现方式（用哈希表直接计数的方式）
```python
from collections import defaultdict

nums = [1,1,1,2,2,3]
freq_dict = defaultdict(int)  # 默认值为0的字典
for num in nums:
    freq_dict[num] += 1  # 元素出现一次，值+1

print(freq_dict)  # 输出：defaultdict(int, {1: 3, 2: 2, 3: 1})

#将其变成列表
freq_list = list(freq_dict.items())#字典的解包
```
c.isdignit()/c.isalpha()判断是否为数字/字母  列表元素拆出："".join(list)
 dic.items()字典解包
```python
dic = {"a": 1, "b": 2}
for key, value in dic.items():
    print(key, value)  # 输出：a 1；b 2
```
```
```
小数的保留：
```python
num = 3.1415926

# 方法1：format() 函数
print("{:.2f}".format(num))  # 输出 '3.14'（保留2位）
print("{:.4f}".format(num))  # 输出 '3.1416'（保留4位）
print("{:.0f}".format(num))  # 输出 '3'（保留0位，取整）

# 方法2：f-string（Python3.6+，更简洁）
print(f"{num:.2f}")  # 输出 '3.14'
print(f"{num:.3f}")  # 输出 '3.142'

# 补零场景（比如保留2位，不足补0）
num2 = 5.1
print(f"{num2:.2f}")  # 输出 '5.10'
```
9.矩阵（加保护圈，以生存游戏为例）
```python
n, m = map(int, input().split())
# 初始化原矩阵
original_matrix = []
for _ in range(n):
    row = list(map(int, input().split()))
    original_matrix.append(row)

# ========== 1. 构建带保护圈的矩阵 ==========
# 保护圈矩阵大小：(n+2)行 × (m+2)列，初始全0
protected_matrix = [[0]*(m+2) for _ in range(n+2)]
# 将原矩阵填充到保护圈的中间（1~n行，1~m列）
for i in range(n):
    for j in range(m):
        protected_matrix[i+1][j+1] = original_matrix[i][j]

# 定义8个邻居方向（行偏移，列偏移）
directions = [(-1, -1), (-1, 0), (-1, 1),
              (0, -1),          (0, 1),
              (1, -1),  (1, 0), (1, 1)]

# ========== 2. 计算新状态（基于保护圈矩阵） ==========
new_matrix = [[0]*m for _ in range(n)]  # 最终输出的新矩阵（无保护圈）
# 遍历原矩阵的每个细胞（对应保护圈的1~n行，1~m列）
for i in range(1, n+1):
    for j in range(1, m+1):
        # 统计活邻居数量（无需判越界！）
        live_neighbors = 0
        for dx, dy in directions:
            x = i + dx
            y = j + dy
            live_neighbors += protected_matrix[x][y]
        
        # 根据规则更新状态（i-1/j-1 对应原矩阵的坐标）
        current_state = protected_matrix[i][j]
        if current_state == 1:  # 当前细胞活着
            if live_neighbors < 2 or live_neighbors > 3:
                new_matrix[i-1][j-1] = 0
            else:
                new_matrix[i-1][j-1] = 1
        else:  # 当前细胞死去
            if live_neighbors == 3:
                new_matrix[i-1][j-1] = 1
            else:
                new_matrix[i-1][j-1] = 0

# ========== 3. 输出结果 ==========
for row in new_matrix:
    print(' '.join(map(str, row)))
```
10.dfs/bfs
dfs如果想要耗时减少不得到tle，则需要进行剪枝
在path的复制时注意浅拷贝问题
```python
```python
def numIslands_dfs(grid):
    if not grid or not grid[0]:
        return 0
    
    n = len(grid)    # 行数
    m = len(grid[0]) # 列数
    count = 0        # 岛屿数量
    # 定义4个方向（上下左右）
    directions = [(-1, 0), (1, 0), (0, -1), (0, 1)]

    # 核心DFS函数：标记当前陆地及其连通陆地为已访问
    def dfs(i, j):
        # 终止条件：坐标越界 或 不是陆地（已访问/水）
        if i < 0 or i >= n or j < 0 or j >= m or grid[i][j] != '1':
            return
        
        # 标记为已访问（改为水，避免重复遍历）
        grid[i][j] = '0'
        
        # 递归遍历4个方向的邻居
        for dx, dy in directions:
            dfs(i + dx, j + dy)

    # 遍历每个单元格
    for i in range(n):
        for j in range(m):
            if grid[i][j] == '1':
                count += 1
                dfs(i, j)  # 启动DFS，标记整个岛屿
    
    return count
```
全排列
```python
def permute(nums):
    res = []
    path = []
    
    def dfs():
        # 终止条件：路径长度达标
        if len(path) == len(nums):
            res.append(path.copy())
            return
        for num in nums:
            if num in path:
                continue
            # 选择：加入路径
            path.append(num)
            # 递归探索下一层
            dfs()
            # 回溯：撤销选择（必须恢复状态）
            path.pop()
    
    dfs()
    return res
```
网格回溯：
 visited = [[False for _ in range(m)] for _ in range(n)] 
 访问过标记成true，然后回溯成false
 bfs
```python
from collections import deque

def bfs_1d_template(nums, target):

    # ========== 1. 边界判空 ==========
    if not nums:
        return False  # 空数组直接返回
    
    n = len(nums)
    res = -1  # 初始化结果（-1表示未找到）
    visited = [False] * n  # 访问标记：避免重复访问同一索引
    
    # ========== 2. 核心BFS逻辑 ==========
    def bfs(start_idx):
        nonlocal res
        # 初始化队列：(当前索引, 步数/进度)
        queue = deque()
        queue.append((start_idx, 0))
        visited[start_idx] = True  # 入队前标记，避免重复
        
        # 核心循环：队列不为空
        while queue:
            cur_idx, step = queue.popleft()
            
            # 终止条件：找到目标
            if nums[cur_idx] == target:
                res = step
                return True  # 找到后立即返回，BFS保证最短步数
            
            # ========== 3. 遍历当前索引的所有邻居（一维场景核心） ==========
            # 场景1：相邻索引（左/右）
            neighbors = []
            # 左邻居：cur_idx-1（需在范围内）
            if cur_idx - 1 >= 0:
                neighbors.append(cur_idx - 1)
            # 右邻居：cur_idx+1（需在范围内）
            if cur_idx + 1 < n:
                neighbors.append(cur_idx + 1)
            
            # 场景2：自定义邻居（如值相等的索引/满足条件的索引）
            # 示例：找所有值等于nums[cur_idx]+1的索引
            # for idx in range(n):
            #     if nums[idx] == nums[cur_idx] + 1 and not visited[idx]:
            #         neighbors.append(idx)
            
            # ========== 4. 处理邻居 ==========
            for nei_idx in neighbors:
                # 未访问的邻居才入队
                if not visited[nei_idx]:
                    visited[nei_idx] = True  # 入队前标记！
                    queue.append((nei_idx, step + 1))
        
        # 遍历完所有可能，未找到目标
        return False

    # ========== 5. 启动BFS（可遍历所有起点/指定起点） ==========
    # 示例1：从索引0开始
    # bfs(0)
    
    # 示例2：遍历所有可能的起点（如值等于target首元素）
    for idx in range(n):
        if nums[idx] == target[0] if isinstance(target, (list, str)) else nums[idx] == target:
            if bfs(idx):
                return res  # 找到则返回最短步数
    
    return res  # 未找到返回-1
```

```python
from collections import deque

def bfs_path_template(board, target):
    # ========== 1. 初始化（网格路径问题固定配置） ==========
    if not board or not board[0] or not target:
        return False
    
    n = len(board)                # 行数
    m = len(board[0])             # 列数
    directions = [(-1,0), (1,0), (0,-1), (0,1)]  # 上下左右
    # 核心：状态元组 = (i, j, 已访问标记, 当前匹配长度)
    # 已访问标记：用字符串/二进制表示（网格用字符串"i,j;i,j"更直观）
    
    # ========== 2. 核心BFS函数 ==========
    def bfs():
        # 遍历所有可能的起点（如单词首字符）
        for i in range(n):
            for j in range(m):
                if board[i][j] != target[0]:
                    continue  # 优化：仅从首字符启动
                
                # 初始化队列：(坐标i, 坐标j, 已访问标记, 当前匹配索引)
                # 已访问标记：用集合存储更高效，这里用字符串便于理解
                visited_mark = f"{i},{j}"
                queue = deque([(i, j, visited_mark, 1)])
                
                # 核心循环：队列不为空
                while queue:
                    x, y, mark, idx = queue.popleft()
                    
                    # 终止条件1：匹配完成（找到目标）
                    if idx == len(target):
                        return True
                    
                    # 遍历4个方向的邻居
                    for dx, dy in directions:
                        nx = x + dx
                        ny = y + dy
                        # 终止条件2：越界 → 跳过
                        if nx < 0 or nx >= n or ny < 0 or ny >= m:
                            continue
                        # 终止条件3：字符不匹配 → 跳过
                        if board[nx][ny] != target[idx]:
                            continue
                        # 终止条件4：当前位置已在路径中（重复访问）→ 跳过
                        if f"{nx},{ny}" in mark:
                            continue
                        
                        # 生成新的访问标记（模拟“选择”）
                        new_mark = mark + f";{nx},{ny}"
                        # 入队：探索下一个字符（模拟“递归”）
                        queue.append((nx, ny, new_mark, idx + 1))
        
        # 所有起点都尝试过，未找到路径
        return False

    # ========== 3. 启动BFS ==========
    return bfs()
```
dp：
1.确定dp的概念/含义
2.写出状态转移方程
3.初始化
4.确定便利顺序
5.打印数组
kande算法：空间优化，不必用数组储存所有结果，解决最大子数组和问题（滚动数组）
```python
def kadane(arr):
    max_current = max_global = arr[0]
    for i in range(1, len(arr)):
        max_current = max(arr[i], max_current + arr[i])
        max_global = max(max_global, max_current)
    return max_global
```
01背包
```python
def zero_one_knapsack_1d(weights, values, capacity):
    n = len(weights)
    # 初始化dp数组：dp[j]表示背包容量j时的最大价值
    dp = [0] * (capacity + 1)
    
    # 遍历每件物品
    for i in range(n):
        # 关键：容量从大到小遍历（避免重复选同一物品）
        for j in range(capacity, weights[i] - 1, -1):
            # 状态转移：取“不选当前物品”或“选当前物品”的最大值
            dp[j] = max(dp[j], dp[j - weights[i]] + values[i])
    
    return dp[capacity]
```
完全背包
```python
def complete_knapsack_1d(weights, values, capacity):
    
    n = len(weights)
    # 初始化dp数组：dp[j]表示背包容量j时的最大价值
    dp = [0] * (capacity + 1)
    
    # 遍历每件物品
    for i in range(n):
        # 关键：容量从小到大遍历（支持重复选当前物品）
        for j in range(weights[i], capacity + 1):
            # 状态转移：取“不选”或“选（可重复）”的最大值
            dp[j] = max(dp[j], dp[j - weights[i]] + values[i])
    
    return dp[capacity]
```
- 若问题是「求最大 / 最小价值」（如基础 01 / 完全背包）：顺序不影响结果（仅影响状态更新时机）；
- 若问题是「求方案数 / 组合数 / 排列数」：顺序直接决定结果（物品先遍历 = 组合数，容量先遍历 = 排列数）。
最长上升子序列
```python
def length_of_lis_dp(nums):
    if not nums:
        return 0
    
    n = len(nums)
    dp = [1] * n  # 初始化：每个元素自身长度为1
    
    for i in range(1, n):
        # 遍历i之前的所有元素j
        for j in range(i):
            # 若nums[j] < nums[i]，则可接在j的子序列后
            if nums[j] < nums[i]:
                dp[i] = max(dp[i], dp[j] + 1)
    
    # 所有位置的最大值即为答案
    return max(dp)
```
非递增子序列
```python
def max_intercepted_missiles(k, heights):
    # Initialize the dp array
    dp = [1] * k

    # Fill the dp array
    for i in range(1, k):
        for j in range(i):
            if heights[i] <= heights[j]:
                dp[i] = max(dp[i], dp[j] + 1)

    # The result is the maximum value in dp array
    return max(dp)


if __name__ == "__main__":

    k = int(input())
    heights = list(map(int, input().split()))

    result = max_intercepted_missiles(k, heights)
    print(result)
```
最长公共子序列
```python
def longest_common_subsequence(text1: str, text2: str) -> int:
    m = len(text1)
    n = len(text2)
    
    # 初始化DP数组：(m+1)行（text1前0~m个字符），(n+1)列（text2前0~n个字符）
    dp = [[0] * (n + 1) for _ in range(m + 1)]
    
    # 状态转移
    for i in range(1, m + 1):
        for j in range(1, n + 1):
            # 字符匹配：继承左上角+1
            if text1[i-1] == text2[j-1]:
                dp[i][j] = dp[i-1][j-1] + 1
            # 字符不匹配：取左边/上边的最大值
            else:
                dp[i][j] = max(dp[i-1][j], dp[i][j-1])
    
    return dp[m][n]
```
不定行输入：
```python
#try...except捕获异常
while True:
	try:
		#正常读取
	except EOFError:
		break
		
#利用sys逐行读取
import sys
for line in sys.stdin:
	line = line.strip()
	#处理每一行

#同样适用于一般的输入读取特别是大量数据输入流优化
data = sys.stdin.read()
lines = data.splitlines()
for line in lines:
	#处理每一行
```
爆栈递归可考虑限制深度
```python
import sys
sys.setrecursionlimit(1<<30)
```
回溯算法的一般步骤如下面伪代码所示。需要注意以下几点：

- 回溯函数返回值以及参数
- 回溯函数终止条件
- 回溯搜索的遍历过程（横向和纵向）

```python
def backtracking(parameters):
	if ... : #终止条件
		#存放结果
		return
	for ... : #选择本层集合中的元素
		#处理节点
		backtracking(...) #参数一般会包含做过的选择的信息
		#撤销处理结果
```

记得考虑能否通过剪枝（去掉不可能的选择）来提高效率。

例：sy134. 组合II

```python
n, k = map(int, input().split())
ls = [int(x) for x in input().split()]
  
def dfs(k, start, path, res):
    if len(path) == k:
        res.append(path[:])
        return
    for i in range(start, n-(k-len(path))+1):#剪枝：过大的i不可能得到满足条件的组合
        path.append(ls[i])
        dfs(k, i+1, path, res)
        path.pop()
        
res = []
start = 0
path = []
dfs(k, start, path, res)
for i in res:
    print(*i)
```
加密解密
```python
# 加密函数：字符ASCII码 + 偏移量
def caesar_encrypt(text, offset):
    result = ""
    for char in text:
        # ord(char)获取ASCII码，加偏移量后用chr转回字符
        ascii_code = ord(char) + offset
        result += chr(ascii_code)
    return result

# 解密函数：单独写开（字符ASCII码 - 偏移量）
def caesar_decrypt(encrypted_text, offset):
    result = ""
    for char in encrypted_text:
        # 解密是加密的逆操作，ASCII码减偏移量
        ascii_code = ord(char) - offset
        result += chr(ascii_code)
    return result

# 主程序演示
if __name__ == "__main__":
    # 输入基础信息
    original_text = input("请输入原始字符串：")
    offset = int(input("请输入偏移量（如5）："))
    
    # 加密
    encrypted = caesar_encrypt(original_text, offset)
    # 解密
    decrypted = caesar_decrypt(encrypted, offset)
    
    # 输出结果
    print(f"\n加密后的字符串：{encrypted}")
    print(f"解密后的字符串：{decrypted}")
```
大小写转换：
```python
# 输入任意字符串
text = input("请输入任意字符串：")

# 1. 全部转为大写（upper()）
upper_text = text.upper()
# 2. 全部转为小写（lower()）
lower_text = text.lower()
# 3. 仅首字符大写，其余小写（capitalize()）
cap_text = text.capitalize()
# 4. 每个单词首字母大写，其余小写（title()）
title_text = text.title()
```
排序：
```python
#有条件的排序
sorted_students = sorted(
    students,
    key=lambda x: (- (x[1]+x[2]+x[3]), -x[1], x[0]))
#冒泡排序
def BubbleSort(arr):
    for i in range(len(arr) - 1):
        for j in range(len(arr) - i - 1):
            if arr[j] > arr[j + 1]:
                arr[j], arr[j + 1] = arr[j + 1], arr[j]
    return arr
```