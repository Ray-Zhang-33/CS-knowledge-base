## 动态规划（DP）

> 动态规划（Dynamic programming），是一种在数学、管理科学、计算机科学、经济学和生物信息学中使用的，通过把原问题分解为相对简单的子问题的方式求解复杂问题的方法。动态规划常常适用于有重叠子问题和最优子结构性质的问题
>
> -- 维基百科

动态规划最核心的思想：**拆分子问题，记住过往，减少重复计算**

如果一个问题，可以把所有可能的答案穷举出来，并且穷举出来后，发现存在重叠子问题，就可以考虑使用动态规划



### 前缀和

找到特定子数组和的问题，可以转化成字数组和其包含的每个前缀和之前的差值



### Kadane 算法

高效的动态规划算法，核心在于维护以当前元素为结尾的最大子数组和，更新全局最大值

1. **初始化**： maxEndingHere 表示在当前位置结束的最大子数组和，初始值为数组的第一个元素。 maxSoFar 表示全局最大子数组和，初始值也为数组的第一个元素
2. **迭代**： 从数组的第二个元素开始迭代。 对于每个元素，计算在当前位置结束的最大子数组和： maxEndingHere = max(nums[i], maxEndingHere + nums[i]) 这表示要么继续当前子数组，要么从当前位置开始一个新的子数组。 更新全局最大子数组和： maxSoFar = max(maxSoFar, maxEndingHere) 如果在当前位置结束的子数组和大于全局最大和，更新全局最大和
3. **返回结果**： 当迭代完成后，maxSoFar 中存储的即为最大子数组和

```python
def maxSubArray(nums):
   maxEndingHere = nums[0]
   maxSoFar = nums[0]
   for i in range(1, len(nums)):
       maxEndingHere = max(nums[i], maxEndingHere + nums[i])
       maxSoFar = max(maxSoFar, maxEndingHere)
   return maxSoFar
# 示例
nums = [-2, 1, -3, 4, -1, 2, 1, -5, 4]
print("最大子数组和为:", maxSubArray(nums)) # 输出: 6
```



### 分治



