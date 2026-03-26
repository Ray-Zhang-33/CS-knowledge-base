# 从输入输出开始

**打印/输出**

```python
print('Hello world!')
print('The value is',10*2) # two arguments separated by ","

print('test',end='')
print('1111',end='')
#test1111

print(12,'Python',True.sep='-')
#12-Python-True
```

- `print()`函数结束后默认自动换行，`end=`作为一个参数可改变此默认行为。将其变为空字符串（取消`\n`），可以将结果输出在同一行。
- `print()`分隔符号默认是空格，每个逗号对应输出中一个空格，可以使用`sep=`参数替换成别的分隔符。

**`pretty print`**

- `print()`和`pprint()`功能基本一样，唯一的区别是`pprint()`模块打印出来的数据格式完整。对于特别长或结构复杂的数据打印，`print()`输出结果可读性较差，适合采用pprint()打印方式。
  
    ```python
    from pprint import pprint
    
    d = {
        "apple": {"juice":4, "pie":5},
        "orange": {"juice":6, "cake":7},
        "pear": {"cake":8, "pie":9}
    }
    
    pprint(d)
    # 结果如下
    '''
    {'apple': {'juice': 4, 'pie': 5},
     'orange': {'cake': 7, 'juice': 6},
     'pear': {'cake': 8, 'pie': 9}}
    '''
    ```
    
- `pprint()`支持手动设定输出宽度
  
    ```python
    #三层嵌套字典
    d = {
        "apple": {
            "juice": {1:2, 3:4, 5:6}, 
            "pie": {1:3, 2:4, 5:7}, 
        },
        "orange": {
            "juice": {1:5, 2:3, 5:6},
            "cake": {5:4, 3:2, 6:5},
        },
        
        "pear": {
            "cake": {1:6, 6:1, 7:8},
            "pie": {3:5, 5:3, 8:7},
        }
    }
    
    #直接打印
    pprint(d)
    # output
    {'apple': {'juice': {1: 2, 3: 4, 5: 6}, 'pie': {1: 3, 2: 4, 5: 7}},
     'orange': {'cake': {3: 2, 5: 4, 6: 5}, 'juice': {1: 5, 2: 3, 5:6}},
     'pear': {'cake': {1: 6, 6: 1, 7: 8}, 'pie': {3: 5, 5: 3, 8: 7}}}
    
    #宽度设定为50
    pprint(d, width=50)
    # output:
    {'apple': {'juice': {1: 2, 3: 4, 5: 6},
               'pie': {1: 3, 2: 4, 5: 7}},
     'orange': {'cake': {3: 2, 5: 4, 6: 5},
                'juice': {1: 5, 2: 3, 5: 6}},
     'pear': {'cake': {1: 6, 6: 1, 7: 8},
              'pie': {3: 5, 5: 3, 8: 7}}}
    
    #宽度设定为30
    pprint(d, width=30)
    # output
    {'apple': {'juice': {1: 2,
                         3: 4,
                         5: 6},
               'pie': {1: 3,
                       2: 4,
                       5: 7}},
     'orange': {'cake': {3: 2,
                         5: 4,
                         6: 5},
                'juice': {1: 5,
                          2: 3,
                          5: 6}},
     'pear': {'cake': {1: 6,
                       6: 1,
                       7: 8},
              'pie': {3: 5,
                      5: 3,
                      8: 7}}}
    ```
    

**输入**

使用`input()`接受命令行输入

```python
print(input('What would you like to print')) 
```

**检查类型**

使用`type()`检查一个对象的数据类型

```python
print(type(1)) # int
print(type(3.14)) # float
print(type('Hello')) # str
print(type(None)) # NoneType
print(type(print)) # builtin_function_or_method
```

**检查是否为特定类型**

使用`isinstance()`来检查一个对象是否为特定类型

```python
print(isinstance(1, int)) # True
print(isinstance(1, float)) # False
print(isinstance(3.14, float)) # True
print(isinstance(3.14, int)) # False
```

**注释**

Python使用`#`作为注释表示同意，同shell语言一样。

```python
print(input('What would you like to print? ')) # Ask the user for input and then print it
```

**空格**

空格一般会被忽略

```python
# 1
print  ( 'Hello'   )
print(   10    *      2)

# 2
print('Hello')
print(10*2)

# 1和2的代码块输出结果完全一样
```

- 但是在行开头和包裹在引号中的不会被忽略

```python
    print('Hello') # Report error due to unexpected indentations at front
print('Hello     world') # Output 'Hello     world'
```

**语句和代码块**

- Python的语句不需要使用`;`作为结尾
- 使用反斜杠`\`来写多行语句
  - 在终端中比较常用
  - 反斜杠必须放在行尾，且后面**不能有任何字符**（包括空格或注释），否则会导致语法错误
  - 不推荐使用，建议优化代码结构
- 如果语句包含在圆括号 `()`、方括号 `[]` 或花括号 `{}` 内，解释器会自动认为语句未结束，允许你直接换行，**不需要**使用反斜杠。这是最常用且最安全的方法
- 不同于其他语言使用花括号`{ }`作为代码块标识，Python使用缩进来组织代码块的结构



# 常见数据类型

- **整数 (int)**：整数，可以是正数、负数，包括零
  - 例如：...，-2，-1，0，1，2，...
- **浮点数 (float)**：正数或负数，不一定是整数，包括零
  - 例如：3.14，-0.12，89.56473
- **字符串 (str)**：一个字符序列，用于存储文本
  - 例如：'Hello'，'we34t&2*'
- **布尔值 (bool)**：真值，要么为真（true），要么为假（false）
- **列表 (list)**：一个有序的对象容器
- **元组 (tuple)**：一个一个**有序的、不可变**的序列容器，就像是一个**不能修改的列表**
- **集合 (set)**：一个由唯一对象组成的无序容器
- **字典 (dict)**：内容是键值对的容器
- **函数**：一段可以通过调用（函数名）来运行的代码
- **类 (class)**：一种用户定义的对象类型
- **none**：表示没有对象



# 基本表达式

- python在声明变量时不需要声明类型，变量的类型也可以直接改变

```python
message = 'Hello there'
message = 3.14
message = True
```

- 如果想引入一个变量但不给它赋值，可以将其赋值为 `None` 

```python
var = None
print(var) # None
```

- 可以同时给多个变量赋值

```python
hello, goodbye = 'Hello', 'Goodbye'
print(hello) # Hello
print(goodbye) # Goodbye
```

- 命名变量时，第一个字符不能是数字。
- 变量名是*区分大小写的。（例如，*`Message` 不等于 `message`）

**选择对象类型**

使用函数 `int()`、`float()`、`str()`、`bool()`、`list()`、`tuple()`、`set()` 和 `dict()`设定/转换对象的类型

```python
var = float(1) # var 指向浮点数 1.0
print(var, type(var)) # 1.0 <class 'float'>

number = input('Enter a number: ') # number 将是一个字符串
number = int(input('Enter a number: ')) # number 将是一个整数
number = float(input('Enter a number: ')) # number 将是一个浮点数

var = 2 # var 默认指向整数 2
var = float(var) # var 现在指向浮点数 2.0
var = str(var) # var 现在指向字符串 '2.0'
```

- 当 `int()` 函数作用于浮点数时，它会截断所有小数位（见下面的代码）。
- 注意 Python 的 input 函数将输入作为'字符串'接收。如果你输入的字符串包含任何非数字字符（除了 0-9 数字之外的其他字符），包括点号（'.'），尝试将其转换为 int 将会失败并报错。

```python
print(int(1.9)) # 1
print(int(-2.6)) # -2

fahrenheit = Celsius*9/5 + 32 # 示例输出：32.0
fahrenheit = int (fahrenheit) # 示例输出：32
```

**常量**

按照惯例，常量通过使用全大写字母命名来标识，单词之间用下划线分隔，例如 `MAX_INT`。

```python
HOURS_PER_DAY = 24
MINUTES_PER_HOUR = 60
```



# 数值运算

- 你可以分别使用**运算符** `+`、`-`、`*`、`/` 以及它们的组合来对数字进行加、减、乘、除运算。
- 你可以使用**幂运算符** `**` 将一个数字**求幂**于另一个数字。

```python
print(10**2) # 10 的 2 次方 (100)
print(2**3)  # 2 的 3 次方 (8)
# 也可以通过指数运算来开方
print(25 ** 0.5) # 5.0
```

- 使用**整数除法运算符** `//`，执行除法运算后舍弃所有小数位，仅保留整数部分（俗称地板除法）。但是如果操作数中包含浮点数则返回浮点数。
  - 可以利用这个特性在程序中截取整数部分

```python
print(10//3) # 10 除以 3 并向下取整 (3)
print(-10//3) # -10 除以 3 并向下取整 (-4)
4.0//2 # 2.0
```

- 取余数：使用**取模运算符** `%` 将一个数除以另一个数并得到余数。

```python
print(10 % 3) # 10 除以 3 的余数 (1)
```

**运算优先级**

从高到低：

1. `**`
2. `*` `/` `//` `%`
3. `+` `-`

**增强赋值运算符**

- `x += 2` 等价于 `x = x + 2`
- `x -= 2` 等价于 `x = x - 2`
- `x *= 2` 等价于 `x = x * 2`
- `x /= 2` 等价于 `x = x / 2`
- `x //= 2` 等价于 `x = x // 2`
- `x %= 2` 等价于 `x = x % 2`

**数值比较**

- `num1 == num2` 如果 `num1` 的值**等于** `num2` 的值则为 `True`，否则为 `False`
- `num1 is num2` 如果 `num1` 的值**等于** `num2` 的值，且 `num1` 和 `num2` **具有相同的类型**则为 `True`，否则为 `False`
- `num1 != num2` 如果 `num1` 的值**不等于** `num2` 的值则为 `True`，否则为 `False`
- `num1 is not num2` 如果 `num1` 的值**不等于** `num2` 的值，或者 `num1` 和 `num2` **具有不同的类型**则为 `True`，否则为 `False`
- `num1 < num2` 如果 `num1` 的值**小于** `num2` 的值则为 `True`，否则为 `False`
- `num1 <= num2` 如果 `num1` 的值**小于或等于** `num2` 的值则为 `True`，否则为 `False`
- `num1 > num2` 如果 `num1` 的值**大于** `num2` 的值则为 `True`，否则为 `False`
- `num1 >= num2` 如果 `num1` 的值**大于或等于** `num2` 的值则为 `True`，否则为 `False`

**浮点数比较**

当你使用 `==` 或 `!=` 比较浮点数时，应该始终使用 `round()` 函数将它们四舍五入到指定的精度：`round(x, n)` 将 `x` 的值四舍五入到 `n` 位小数。

```python
print(round(0.1 + 0.2, 1) == round(0.3, 1)) # True
```

`round()` 函数使用[银行家舍入法](https://en.wikipedia.org/wiki/Rounding#Round_half_to_even)（四舍六入五成双）。遇到 .5 的情况时，取最近的偶数整数。

```python
print(round(4.5,0)) # 4.0
print(round(5.5,0)) # 6.0
print(round(-4.5,0)) # -4.0
print(round(-5.5,0)) # -6.0
```

**数值函数**

Python 提供了函数 `int()`、`float()`、`abs()`、`pow()`、`round()`来处理数字

```python
# 将字符串转换为数字并相加
print(int('3') + float('2.0')) # 5.0

# -5 的绝对值
print(abs(-5)) # 5

# 2 的 4 次方，与2 ** 4相同
print(pow(2, 4)) # 16

# 将 3.567 四舍五入到 2 位小数
print(round(3.567, 2)) # 3.57
```

**进制转换**

- 十进制转其他进制——调用进制转换函数

```python
print(bin(10)) # 0b1010
print(oct(100)) # 0o144
print(hex(1033)) # 0x409

E = '0256'
E = oct(int(code)) # 0o400
```

- 其他进制转十进制——使用 `int()` 函数

```python
# 二进制转十进制
s = '1001'
print(int(s,2)) # 输出9

# 八进制转十进制
s = '1001'
print(int(s,8)) # 输出513
```

**最大值最小值函数 min(), max()**

```python
# 常规用法，对可迭代对象求最小值
a = min(1, 2, 3)
print(a)

b = [1, 2, 3]
res = min(b)
print(res)

# 当第二参数 key 不为空时，以 key 的函数对象为依据进行判断
a = [1, 2, 3, -4]
res1 = min(a)
res2 = min(a, key=lambda x: abs(x))
print(res1)
print(res2)
# 输出结果 -4    1

# 翻转字典
# 对字典进行数据操作时，默认只会对 key，而不是 value
# 若是想求得字典中值最大的那组数据需要先用 zip 函数进行翻转
dict = {1: 'c', 2: 'b', 3: 'a'}
min_dict1 = min(dict)
min_dict = min(zip(dict.values(), dict.keys()))
print(min_dict1)
print(min_dict)

# 输出结果 1    ('a', 3)
```



# 字符串操作

- Python 不区分 `' '` 和 `" "`，输出结果相同。在引号包裹的内部使用同样的引号会导致错误，使用不同类型的引号来表示引号字符。

  ```python
  print("Penny's dog") # Penny's dog
  print('Penny said, "This is my dog".') # Penny said, "This is my dog".
  ```
  
  - **转义：** 在包含引号或其他特殊字符的字符串字面量中，使用反斜杠对这些字符进行转义，使其作为字符被处理。

  ```python
  print('Penny\'s dog') 
  # Penny's dog

  print('This is one line.\nThis is a second line')
  # This is one line.
  # This is a second line

  print('Here\tThere') # \t 等于 4 个空格，也称为 '制表符'
  #Here    There
  ```

- 使用三引号可创建多行字符串

  ```python
  text = '''This is one line.
  This is a second line.'''
  print(text)
  # This is one line.
  # This is a second line.
  
  text = """This is one line.
  This is a second line."""
  print(text)
  # This is one line.
  # This is a second line.
  ```
  
  - 它会保留引号内的字符格式

    ```python
    print('''line1
    line2
       line3''')
    #line1
    #line2
    #   line3
    ```

**向数字一样操作字符串**

一些数值操作例如 `+`、`*`、`+=`在Python中可以对字符串使用

```python
first_name = 'Leo'
last_name = 'Tolstoy'
full_name = first_name + ' ' + last_name
print(full_name) # Leo Tolstoy

name = 'Leo'
name += ' '
name += 'Tolstoy'
print(name) # Leo Tolstoy

print('a' * 10) # aaaaaaaaaa
```

**字符串比较**

- 如果 `str1` 和 `str2` 的字符序列相同，则 `str1 == str2` 为 `True`，否则为 `False`
- 如果 `str1` 和 `str2` 的字符序列不相同，则 `str1 != str2` 为 `True`，否则为 `False`
- 如果 `str1` 作为子串出现在 `str2` 中，则 `str1 in str2` 为 `True`，否则为 `False`
- 如果 `str1` 不作为子串出现在 `str2` 中，则 `str1 not in str2` 为 `True`，否则为 `False`
- 如果 `str1` 在字典顺序上小于 `str2`（即会出现在字典中更早的位置），则 `str1 < str2` 为 `True`，否则为 `False`
- 类似地，我们还有 `str1 <= str2`、`str1 > str2` 和 `str1 >= str2`

```python
print('fish' in 'selfishness') # True
print('fine' in 'selfishness') # False
print('AA' < 'AB') # True
print('A' < 'AA') # True
```

**转换为字符串**

- `str()` 函数：将非字符串对象转换为字符串。

```python
num = 3
message = str(num*num)
print(message) # 9
print(type(message)) # <class 'str'>
```

**获取字符串的长度**

- 使用`len()` 函数：

```python
print(len('abcde')) # 5
```

**字符串查找**

1. `str.find()`

   ```python
   str.find(sub,start,end)
   ```

   - `str.find("an")` 返回子字符串 "an" 的最低索引，如果没有找到子字符串，则返回 -1。

   - 搜索的字符串必须是连续的字符，有间隔则搜索不到。

2. `str.rfind()`

   ```python
   str.rfind(sub,start,end)
   ```

   - `str.rfind()` 返回在切片 `s[start:end]` 中找到子字符串 `sub` 的最高索引。如果找不到该子项，则返回 `-1``
   - ``start` 和 `end` 是可选参数。

3. `str.index()`

   - 与 `find()` 类似，`str.index()` 返回字符串中找到的子字符串的最低索引。当找不到子字符串时，它会引发 `ValueError`。

4. `str.rindex()`

   - 与 `find()` 类似，`str.rindex()` 返回在字符串中找到的子字符串的最高索引。当找不到子字符串时，它会引发 `ValueError`。

5. `re.search()`

   ```python
   re.search(pattern, string, flags=0)
   ```

   - 扫描字符串，查找正则表达式模式产生匹配项的第一个位置，并返回相应的匹配对象。如果字符串中没有位置与模式匹配，则返回 `None`。请注意，这不同于在字符串中的某个位置找到零长度匹配。

   ```python
   import re
   string = 'banana'
   pattern = 'no'
   match = re.search(pattern, string) # 返回匹配对象
   print(match)
   # 输出: None
   ```

   实例化的匹配结果可以调用 `.start()`、`.end()`、`.span()` 来获得匹配的开始和结束索引。

**字符串替换**

```python
str.replace(old, new, [count])
```

- 返回字符串的副本，其中所有出现的子字符串 *old* 都将被替换为 *new*。如果给出了可选参数 *count*，则只替换前 *count* 次出现

- 注意：原字符串并未更改，仅生成了一个更改后的实例

**常见字符串函数一览**

- `str.capitalize()` - 返回字符串，其首字母大写，其余字母小写
- `str.count()` - 返回指定值在字符串中出现的次数
- `str.endswith()` - 如果字符串以指定值结尾，则返回 True
- `str.find()` - 在字符串中搜索指定值，并返回首次找到时的索引（如果未找到则返回 -1）
- `str.format()` - 返回按指定格式格式化的字符串
- `str.isalpha()` - 如果字符串中的所有字符都是字母，则返回 True
- `str.isdigit()` - 如果字符串中的所有字符都是数字，则返回 True
- `str.islower()` - 如果字符串中的所有字符都是小写，则返回 True
- `str.isspace()` - 如果字符串中的所有字符都是空白字符（即空格、制表符或换行符），则返回 True
- `str.isupper()` - 如果字符串中的所有字符都是大写，则返回 True
- `str.lower()` - 返回转换为小写的字符串（**所有**的大写字母都将被转换成小写字母）
- `str.lstrip()` - 返回从左侧去除空白字符后的字符串
- `str.replace(old, new)` - 返回将 `old` 替换为 `new` 后的字符串
- `str.rfind()` - 在字符串中搜索指定值，并返回最后找到时的索引（如果未找到则返回 -1）
- `str.rstrip()` - 返回从右侧去除空白字符后的字符串
- `str.split()` - 使用指定的分隔符拆分字符串，并将结果作为列表返回
- `str.startswith()` - 如果字符串以指定值开头，则返回 True
- `str.strip()` - 返回从两端去除空白字符后的字符串
- `str.title()` - 返回将每个单词的首字母大写的字符串
- `str.upper()` - 返回将每个字符都转换为大写的字符串



# 布尔值

Python中的各种变量和对象具有布尔值

```python
print(bool(''))     # False —— 空字符串的布尔值为 False
print(bool(' '))    # True  —— 只要有内容即为 True，比如空格
print(bool('abc'))  # True

print(bool(0))      # false -- 数字0的布尔值是false
print(bool('0'))    # True —— '0' 是一个包含字符 `'0'` 的非空字符串，所以为 True

bool([])            # False -- 空列表是false
bool([0])           # True -- 有元素的列表为True
```

布尔运算：

```python
# ‘与’ 和 ‘或’关系
print(3<5 and 'a'<'b' ) # True
print((3<5) or (1+1==3)) # True

# 示例
guess = int(input('Enter a number: '))
print('Your number is between 2 and 5?')
print(guess>2 and guess<5)
```



# if 语句

if 语句的语法如下：

```python
if # <表达式>:
	# <语句块>  
else # <表达式>:
	# <语句块>  

if # <表达式>:
	# <语句块>  
elif # <表达式>: # 即 else if 的缩写
	# <语句块> 
```

代码块必须通过**缩进**来表示，可以使用制表符或空格符进行缩进。**缩进方式必须保持一致**，否则 Python 会报错。

```python
# 错误示例
if True:
	print('Hello') # 使用制表符缩进
  print('Hello') # 使用 4 个空格缩进
   print('Hello') # 使用 5 个空格缩进
```

- 标准做法是使用 4 个空格进行缩进。

- `if` 后面的语句块必须至少包含一条语句。通常使用 `pass` 语句作为未完成代码的占位符——它是一个什么都不做的语句。

```python
if True:
	pass # 代码块中必须至少有一条语句
```

- 如果在 if 语句块内部定义变量，那么该变量仅在执行该语句块时才会被定义。这可能会导致一些意想不到的错误。

- 如果 `if` 代码块中只有一条语句，可以将其与头部放在同一行。`elif` 和 `else` 也同样适用。不要忘记冒号（“:”）。

```python
number = int(input('你最喜欢的数字是多少？ '))
if number == 42: print('那也是我最喜欢的数字！')
elif number == 21: print('那是我第二喜欢的数字')
else: print('那不是我最喜欢的数字。')
```



# while 语句

示例：

```python
string = 'The quick brown fox jumped over the lazy dog'
occurrences = 0
i = 0
while i < len(string):
    if string[i] == 'e':
        occurrences += 1
    i += 1
print("字母 'e' 出现了", occurrences, "次") # 字母 'e' 出现了 4 次
```

- 可以使用 `continue` 语句跳转到循环的下一次迭代。（跳过本次循环中剩余代码，继续下一次迭代）
- 可以使用 `break` 语句完全跳出循环。
- 也可以在 while 语句中使用 `pass`。

**while - else：**

```python
while 条件:
	语句
	break
else:
	语句
```

与 for - else 类似，如果循环正常执行结束（没有被 break 中断），则会执行 else 中的语句。



# for 语句

```python
for '变量' in [序列]:
	# 代码块
```

- [序列] 可以是数字和字符串。

- range 函数参考列表章节。

**for - else：**

- 当 for 循环正常执行完毕（即没有被 `break` 中断），则执行 `else` 中的语句
- 如果中途遇到 `break`，则不会执行 `else` 中的语句
- `continue` 不影响 `else` 的执行

```python
for n in range(10, 20):
	for i in range(2, n):
		if n % i == 0:
			break
	else:
		print(f'{n} 是一个质数')
```



# 文件操作

- Python 的 `open` 函数返回一个文件对象，代表我们打开的文件。
- 打开文件后，我们需要关闭文件。

```python
# 以写入模式打开文件
f = open('myfile', 'w')

# 写入文件
f.write('some text')

# 使用完毕后关闭文件
f.close()

# 再次以读取模式打开文件
f = open('myfile', 'r')

# read 返回文件中的所有数据
data = f.read()

# 使用完毕后关闭文件
f.close()

print(data)
```

- 两个最常用的参数

  - 文件名：open 的第一个参数也是唯一必须的参数是要打开的文件名。可以使用绝对路径或相对路径。如果使用相对路径，则相对于 Python 执行目录——通常情况下，该目录与程序所在目录相同。

  - 模式：open 的第二个参数是模式——指明文件是以读取还是写入等模式打开。如果不指定模式，Python 默认文件是文本文件，且以读取模式打开。

    | 字符  | 含义                           |
    | ----- | ------------------------------ |
    | `'r'` | 读取（默认）                   |
    | `'w'` | 写入，会先清空文件             |
    | `'a'` | 写入，如果文件存在则追加到末尾 |
    | `'x'` | 独占创建，如果文件已存在则失败 |
    | `'b'` | 二进制模式                     |
    | `'t'` | 文本模式（默认）               |
    | `'+'` | 打开用于更新（读写）           |
  
- 其他方法

```python
# 写入文件
f.write('some text')

# 使用完毕后关闭文件
f.close()

# read 返回文件中的所有数据
data = f.read()
```

- 注意：如果文件中已有内容，应使用 `'a'` 模式进行写入，否则会先清空文件内容再写入新内容。




**使用 `with` 方法打开文件**

`with` 代码块始终确保资源被关闭，即使代码块内发生异常也是如此。当控制流退出代码块时，资源会被自动关闭。

```python
# 以写入模式打开文件
with open('myfile', 'w') as f:
    f.write('some text')

# 控制流退出 with 代码块时，f 自动关闭

# 再次以读取模式打开文件
with open('myfile', 'r') as f:
    # read 返回文件中的所有数据
    data = f.read()

print(data)
```

- 读取文本文件

  - 文件对象的 `read()` 方法返回一个字符串（对于文本文件）或字节序列（对于二进制文件），包含文件的全部内容。
  - 如果操作的是文本文件，`readline()` 方法允许程序读取到（包括）下一个换行符（`'\n'`）为止的内容。（逐行读取）
    - 该方法也可与三引号换行方式配合使用。

  ```python
  # 设置一个用于读取的文件
  with open('myfile', 'w') as file:
      file.write('Line 1: Some text\n') # 注意：写入文件时需要包含换行符
      file.write('Line 2: Some more text')
      
  # 演示 readline() 方法
  with open('myfile', 'r') as file:
      line_one = file.readline()
      line_two = file.readline()
      
  print(line_two) # 只打印文件的第二行
  print(line_one.endswith('\n')) # line_one 的最后一个字符是换行符
  print(line_two.endswith('\n')) # line_two 不以换行符结尾
  # Line 2: Some more text
  # True
  # False
  ```

- 注意：`read()` 和 `readline()` 方法是累积的——在文件关闭之前，这些读取方法会跳过之前已通过 `read()` 或 `readline()` 调用读取过的内容。因此，如果 `read()` 读取了整个文件，后续任何 `read()` 或 `readline()` 调用都只会返回空字符串。

  ```python
  # 设置一个用于读取的文件
  with open('myfile', 'w') as file:
      file.write('Line 1: Some text\n') 
      file.write('Line 2: Some more text')
  
  # 演示在调用 read() 之后再调用 readline() 和 read()
  with open('myfile', 'r') as file:
      content = file.read() # 这读取了文件的全部内容
      next_line = file.readline() # 这次 readline() 调用不会返回任何内容
      more_content = file.read() # 这次 read() 调用也不会返回任何内容
      
  print(next_line == "")
  print(more_content == "")
  ```



# 内置数据结构

> A **data structure** is the means by which a program stores pieces of information (i.e., *data*) in a systematic way (i.e., *structured*) so that it can be handled and processed during the program's execution.

Python内置的常见容器类型数据结构特点对比：

| 格式 | 可修改 | 可索引 | 顺序 | 可重复 |
| --- | --- | --- | --- | --- |
| list | 是 | 是 | 有，可更改 | 是 |
| tuple | 否 | 是 | 有，不可更改 | 是 |
| set | 是 | 否 | 无，全随机 | 否 |
| dictionary | 是 | 是（通过Key） | 有（v.3.7之后） | KEY不可重复，Value可重复 |



## list（列表）

### 基本概念

列表是一个有序的对象容器，每个对象称为列表的一个*元素*，可以为空。其**包含的元素可以是任何类型**，且**不必全部是同一类型**。

列表是由一系列表达式组成的序列，每个表达式引用一个对象，用逗号分隔，并用方括号括起来。例如：

- `[2, 4, 6, 8]`
- `['cat', 'mouse', 'cat', 'mouse']`
- `[1, 3.14, 'a', True]`
- `[]`（空列表）

**Python列表的独特之处**

Python 的`list` 是“最灵活”的容器型数据结构之一。在其他编程语言中，类似的结构是数组，其定义使用及常见的操作，相比python都更为繁琐；而且不支持python列表的动态扩容**，**异构存储等特性，没有丰富的诸如切片、推导式、内置的排序反转插入等语法糖。

不过，Python是以牺牲性能为代价，换取的这些强大的功能。从**性能（速度）**和**内存效率**的角度来看，Python 的 `list` 是主流编程语言中**效率较低**的数据结构之一。其底层实现是一个**存储对象指针（引用）的数组**，导致内存开销大，且数据在内存中分散储存，以及每次访问元素进行运算时，解释器都要动态检查类型。

- 如果追求**开发效率**和**代码灵活性**，处理小规模数据或逻辑控制，Python `list` 是**最好用**的工具之一。
- 然而如果需要**运行速度**和**内存节省**（特别是处理百万级以上数据），Python `list` 是**最差**的选择之一。此时应使用 **NumPy**、**C扩展**，或者直接使用 **C++/Rust/Go**。

### 常用的列表方法

- **获取长度：** `len()` 函数
- **访问元素：** 索引运算符 `[]`
- **检查元素是否存在：** 使用 `in` 关键字
- **修改元素：** `x[0] = 'z'`
- **反转元素：** `reverse()`
- **添加元素：** `append()`、`insert()`、`extend()`、`+` 运算符
- **删除元素：** `pop()`、`del`、`remove()`、`clear()`
- **其他：** `count()`、`index()`、`sum()`、`all()`、`any()`、`join()`
- **函数式编程：** Python 3 还提供了 `map()`、`reduce()` 和 `filter()` 函数。

**获取长度：**

使用 `len()` 函数获取列表中的元素个数：

```python
print(len([1, 2, 3])) # 3 个元素
print(len(['12', '45'])) # 2 个元素
print(len([1, 3.14, 'hello', True])) # 4 个元素
print(len([])) # 0 个元素
```

**访问元素和切片：**

1. 列表中的每个元素都有一个唯一的索引，**从 0 开始**。因此，第一个元素的索引为 0，第二个元素的索引为 1，依此类推。可以使用索引运算符 `[]` 来引用列表中的元素。
2. 索引也可以是负数。最后一个元素的索引为 -1，倒数第二个元素的索引为 -2，依此类推。
3. 还可以使用索引运算符获取列表的*切片*。切片的语法是 `list[begin:end]`，其中 `begin` 是起始索引，`end` 是结束索引。`end` 索引不包含在内。（`x[0:3]` 返回索引 0 到 2 的元素）
4. 切片时也可以使用负索引
   - 如果不指定起始索引，则默认为 0。如果不指定结束索引，则默认为列表的长度。如果两者都不指定，则返回整个列表。
5. Python 允许在切片中添加第三个参数来控制*步长*。带步长的切片语法是 `list[begin:end:step]`，其中 `step` 是一个整数。

```python
# 索引
x = ['a', 'b', 'c', 'd', 'e']
print(x[0])# a
print(x[3])# d

# 负index索引
x = ['a', 'b', 'c', 'd', 'e']
print(x[-1])# e
print(x[-2])# d

# 切片，从开头到第三个元素
x = ['a', 'b', 'c', 'd', 'e']
print(x[0:3])# ['a', 'b', 'c']

# 切片，从第二个到倒数第二个元素。注意`end` 索引不包含在内
x = ['a', 'b', 'c', 'd', 'e']
print(x[1:-1])# ['b', 'c', 'd']

# 切片，缺少begin和end的情况
x = ['a', 'b', 'c', 'd', 'e']
print(x[:3])# ['a', 'b', 'c'] 与 range 一样，不包含最后一个索引值
print(x[1:])# ['b', 'c', 'd', 'e']
print(x[:])# ['a', 'b', 'c', 'd', 'e']  # 切片整个列表时，结束值可以大于列表长度

# 切片，控制步长
x = ['a', 'b', 'c', 'd', 'e']
print(x[::2]) # 每隔一个元素
print(x[::3]) # 每隔两个元素
print(x[::-1]) # 反转所有元素
print(x[::-2]) # 反转后每隔一个元素
# 结果
['a', 'c', 'e']
['a', 'd']
['e', 'd', 'c', 'b', 'a']
['e', 'c', 'a']
```

**列表也可以像字符串那样进行加、乘**

```python
>>> [1,2] * 5
[1, 2, 1, 2, 1, 2, 1, 2, 1, 2]

>>> [1,2] + [1] + [36]
[1, 2, 1, 36]
```

**检查元素是否存在：**

```python
x = ['a', 'b', 'c', 'd', 'e']
if 'c' in x:
    print("'c' 在列表中")# 'c' 在列表中
else:
    print("'c' 不在列表中")
```

**查找元素索引**

- 可以使用 `index()` 方法查找指定值第一次出现的索引。如果值不存在，Python 会引发 ValueError。

```python
x = [1, 3, 7, 8, 7, 5, 4, 6, 8, 5]
print(x.index(7))# 2
```

**修改元素：**

可以通过索引运算符引用元素，然后赋值来修改元素的值：

```python
x = ['a', 'b', 'c', 'd', 'e']
x[0] = 'z'
print(x)# ['z', 'b', 'c', 'd', 'e']
```

**反转元素：**

可以使用 `reverse()` 方法反转列表中元素的顺序：

```python
x = ['dog', 'cat', 'mouse', 'horse', 'goat']
x.reverse()
print(x)# ['goat', 'horse', 'mouse', 'cat', 'dog']
```

**添加元素：**

- 可以使用 `append()` 方法在列表末尾添加一个元素：
  - 当append对象是列表时，这个列表将作为单个元素插入到现在的列表，形成列表嵌套
  

```python
x = ['a', 'b', 'c', 'd', 'e']
x.append('f')
print(x)# ['a', 'b', 'c', 'd', 'e', 'f']
```

- 可以使用 `insert()` 方法在指定索引处插入一个元素：
  - 同样可以在列表中插入列表
  

```python
x = ['a', 'b', 'c', 'd', 'e']
x.insert(2, 'x')
print(x)# ['a', 'b', 'x', 'c', 'd', 'e']
```

- 可以使用 `extend()` 方法将另一个列表中的元素扩展到当前列表中：
  - 与 append 的不同之处是：extend 要求的参数是列表，且插入的列表不是单独的元素，而是“粘合”到当前列表的末尾
  

```python
x = ['a', 'b', 'c', 'd', 'e']
y = ['x', 'y', 'z']
x.extend(y)
print(x)# ['a', 'b', 'c', 'd', 'e', 'x', 'y', 'z']
```

- 可以使用 `+` 运算符连接两个列表：

```python
x = ['a', 'b', 'c', 'd', 'e']
y = ['f', 'g', 'h']
print(x + y)# ['a', 'b', 'c', 'd', 'e', 'f', 'g', 'h']
```

**删除元素：**

- 可以使用 `pop()` 方法通过索引删除元素
- 如果 `pop()` 没有指定索引，则删除最后一个元素，被删除的元素会被返回

```python
x = ['a', 'b', 'c', 'd', 'e']
print(x.pop(2))
print(x)
print(x.pop())
print(x)
# 结果 
c
['a', 'b', 'd', 'e']
e
['a', 'b', 'd']
```

- 可以使用 `del` 关键字通过索引删除任意元素：

```python
x = ['a', 'b', 'c', 'd', 'e']
del x[1]
print(x)# ['a', 'c', 'd', 'e']
```

- 可以使用 `remove()` 方法删除第一个匹配给定值的元素：
  - remove 方法会先遍历列表找到元素，再执行删除
  

```python
x = ['a', 'b', 'c', 'd', 'e', 'c']
x.remove('c')
print(x)# ['a', 'b', 'd', 'e', 'c']
```

- 可以使用 `clear()` 方法删除列表中的所有元素：

```python
x = ['a', 'b', 'c', 'd', 'e']
x.clear()
print(x)# []
```

**统计元素出现次数**

- 可以使用 `count()` 方法统计指定值在列表中出现的次数：

```python
x = [1, 3, 7, 8, 7, 5, 4, 6, 8, 5]
print(x.count(7))# 2
```

**计算列表所有元素之和**

- 使用`sum()` 计算列表的总和。其可以接受浮点值。但如果列表包含字符串会报错。


```python
print(sum([1, 3, 7, 8, 7, 5, 4, 6, 8, 5]))# 54
```

**列表排序**

- 可以使用 `sort()` 方法对列表元素进行排序，该方法使用 `<` 运算符比较元素的值来确定顺序。

```python
x = [1, 5, 4, 2, 3]
x.sort()
print(x)# [1, 2, 3, 4, 5]

x = ['c', 'a', 'e', 'b', 'd']
x.sort()
print(x)# ['a', 'b', 'c', 'd', 'e']
# 如果存在大写字母，则它排在小写字母之前，因为在 ASCII 码表中，大写字母排位在前
```

- 可以通过传递关键字参数 `reverse=True` 进行降序排序：

```python
x = [1, 5, 4, 2, 3]
x.sort(reverse=True)
print(x)# [5, 4, 3, 2, 1]
```

- 也可以使用 `sorted` 函数进行排序：
  - 与 `x.sort()` 函数的区别是，`sorted` 仅将结果存入变量中而不会改变原列表，而 `sort()` 会直接改变原列表。


```python
x = [1, 5, 4, 2, 3]

y = sorted(x)
print(y)# [1, 2, 3, 4, 5]
print(x)# [1, 5, 4, 2, 3]

y = sorted(x, reverse=True)
print(y)# [5, 4, 3, 2, 1]
```

**使用函数进行排序**

- 假设有一个单词列表，想按长度排序。如果直接使用 sort() 方法，会得到错误的结果——它会按字母顺序排序。
- 你需要做的是使用一个函数进行排序，该函数为列表中的每个元素返回一个你想要排序依据的值。在这种情况下，我们想按长度排序，所以可以使用 `len()` 函数。

```python
x = ['dog', 'chicken', 'mouse', 'horse', 'goat', 'donkey']
x.sort(key=len)
print(x)# ['dog', 'goat', 'mouse', 'horse', 'donkey', 'chicken']

# 长度相同的元素，不改变其原有顺序
```

**遍历列表**

- 逐个遍历列表中的元素是很常见的操作。可以使用索引访问每个元素，并使用 `while` 语句遍历整个列表。但更好的方式是使用 `for` 循环，它正是为此类操作而设计的。

```python
# while和for循环遍历
vowels = ['a', 'e', 'i', 'o', 'u']
i = 0
while i < len(vowels):
    print(vowels[i])# a e i o u
    i += 1

vowels = ['a', 'e', 'i', 'o', 'u']
for v in vowels:
    print(v)# a e i o u
```

**枚举**

有时在遍历列表时，需要同时使用元素的**索引**和**值**。可以通过 `enumerate()` 函数实现。（这个函数将每个变量与其索引关联起来）

```python
vowels = ['a', 'e', 'i', 'o', 'u']
for i, v in enumerate(vowels): # i 索引, v 变量
	print('索引', i, '处的元音是', v)

#索引 0 处的元音是 a
#索引 1 处的元音是 e
#索引 2 处的元音是 i
#索引 3 处的元音是 o
#索引 4 处的元音是 u
```



### 列表进阶操作

- `all()` 如果使用 `bool()` 函数计算时所有元素都为 `True`，则返回 `True`。

```python
print(all([True, True, True]))# T
print(all(['a', 'a', 'a']))# T
print(all(['', 'a', 'b']))# F
print(all([' ', 'a', 'b']))# T 注意空字符串布尔值为 False，只要有内容即为 True，即使是空格。例子在布尔值章节
```

- `any()` 如果使用 `bool()` 函数计算时有任意元素为 `True`，则返回 `True`。

```python
print(any([False, True, True]))# T
print(any(['a', 'a', 'a']))# T
print(any(['', 'a', 'b']))# T
print(any([False]))# F
```

- `join()` 语句：将序列元素元素聚合变成字符串，在字符串上应用

  - join 接受一个序列或者一个生成器
  - 如果 `join()` 应用于空字符串，则所有字符被“粘合”在一起
  - 列表内容需为字符串，否则会报错

```python
tape = [0, 0, 1, 1, 1, 0]
str_tape = [str(symbol) for symbol in tape] # ['0', '0', '1', '1', '1', '0']

''.join(str_tape) # '001110'
'+A+'.join(str_tape) # '0+A+0+A+1+A+1+A+1+A+0'
'|'.join(str_tape) # '0|0|1|1|1|0'
```

- `split()` 语句：通过指定的分隔符将字符串分割成列表，在字符串上应用

```python
print('09.05.1998'.split('.')) # ['09', '05', '1998']

z = '12:30:45'
print(z.split(':')) #['12', '30', '45']

# 如果分隔符前没有元素，会出现一个空值
'aXaaXaaaXaaaXaaXaX'.split('a')
['', 'X', '', 'X', '', '', 'X', '', '', 'X', '', 'X', 'X'] # 注意第一个元素
```

如果括号里什么都不填，默认分隔符是空格，而且不管几个空格都会自动分割。

```python
words = 'we are  the      champine'
word = words.split()
print(word) # ['we', 'are', 'the', 'champine']
```

- **`range`函数**：它产生一个列表，从给定的起始数字开始，到给定的结束数字之前结束，即不包含给定的结束数字。
- 可以自定义起始和结束数值，以及步长，参考代码说明。


```python
range(start,stop,[step]) # 默认 step = 1
range(1,100,2)  # 从1到99，步长为2

# 示例
print(list(range(0,10,1)))# [0,1,2,3,4,5,6,7,8,9]
```

**List comprehension（列表推导式）**

列表推导式（list comprehension）提供了一种优雅的生成列表的方法，能用一行代码代替十几行代码，而且不损失任何可读性。**而且，性能还快很多很多。**列表解析是Python迭代机制的一种应用。是一个将一个列表（实际上是任意可迭代对象）转换成另一个列表的工具。在转换时，每个元素都可以按照某个条件被包含在新的列表中，并根据需要做出一些变换。

普通的生成列表方式：

```python
x = range(5)
y_list = []
y_set = set()
y_dict = {}

for z in x:
    y_list.append(z*z-z)
    y_set.add(z*z-z)
    y_dict[z] = z*z-z
    
print(y_list)
print(y_set)
print(y_dict)
#[0, 0, 2, 6, 12]
#{0, 2, 12, 6}
#{0: 0, 1: 0, 2: 2, 3: 6, 4: 12}
```

使用列表推导式的方式：

`new_list = [expression_for_member for member in *iterable/* if *condition*]`

- *expresion_for_member*是表达式
- *member*是可迭代的对象或值
- *iterable*是list, set, 序列生成器或可以一次返回其元素的任何其他对象
- if 是过滤条件

```python
x = range(5)

y_list = [z*z-z for z in x] #z*z-z 是表达式，z是member，x=range(5)是循环对象
y_set = {z*z-z for z in x}
y_dict = {z: z*z-z for z in x}

print(y_list)
print(y_set)
print(y_dict)
#[0, 0, 2, 6, 12]
#{0, 2, 12, 6}
#{0: 0, 1: 0, 2: 2, 3: 6, 4: 12}
```

```python
>>> my_list = [a * 2 for a in range(5) if a > 0] #限制member大于0
>>> my_list
[2, 4, 6, 8]
```



### 列表的其他应用

**列表嵌套**

列表的元素也是列，可以单独取出每个列表元素的值

```python
numbers = [[1,2,3],[3,4,5],[6,7,8]]
print(len(numbers)) #3
print(numbers[0]) #[1,2,3]
print(numbers[0][0]) #1

numbers.reverse()
print(numbers)#[[6, 7, 8], [3, 4, 5], [1, 2, 3]]
```

**字符串作为列表**

- 在 Python 中，可以将字符串视为字符列表。可以使用索引访问字符，也可以获取字符串的切片。

```python
x = 'abcd'
print(x[1]) #b
```

- `[]` 索引运算符的结果始终返回一个字符串。即使对于单个字符的字符串也是如此。

```python
x = 'a'
print(x[0]) #a
print(x[0] == x) #True
print(type(x[0])) #<class 'str'>
```

- 尽管字符串可以使用类似列表的索引，但是字符串是不可变的，不能通过索引重新赋值。

```python
# 字符串不能使用索引重新赋值
x = 'abcd'
x[1] = 'X'
print(x)
#TypeError: 'str' object does not support item assignment
```

- **字符串切片**：列表切片的语法同样适用于字符串

```python
y = 'abcdef'
print(y[1:3])
print(y[1:-2])
#bc
#bcd
```

**文件作为列表**

- **`readlines()` 函数读取**： `readline()` 单行读取文件，`read()` 读取全部内容，而`readlines()` 是两者的折中：读取全部内容但逐行返回结果成为列表。

```python
# 设置用于读取的文件
with open('myfile', 'w') as file:
    file.write('Line 1: Some content\n')
    file.write('Line 2: ...\n')
    file.write('Line 3: Last line')
    
with open('myfile', 'r') as file:
    content = file.readlines()
    
print(content) # 注意包含换行符的行会保留换行符
# ['Line 1: Some content\n', 'Line 2: ...\n', 'Line 3: Last line']
```

- **`writelines()` 函数写入**：一次写入多行内容。但注意给定的内容需为列表格式的字符串，且每行都应以换行符`\n`结尾，否则所有内容会写在同一行。

```python
lines = ['Line 1: The cat\n', 'Line 2: sat on\n', 'Line 3:', ' the mat']

with open('myfile', 'w') as file:
    file.writelines(lines)

# 打开文件查看结果
with open('myfile', 'r') as file:
    content = file.readlines()
    for line in content:
        print(line) # 若想消除结果中的空行，改为 print(line, end='')
#Line 1: The cat
#
#Line 2: sat on
#
#Line 3: the mat
```

- **将文件作为列表处理**：由于逐行处理文件是非常常见的任务，Python 允许使用 `for` 命令遍历文件的行，就像文件对象是一个行列表一样。

```python
# 设置用于读取的文件
with open('myfile', 'w') as file:
    line_one = 'Line 1: Some content\n'
    line_two = 'Line 2: ...\n'
    line_three = 'Line 3: Last line'
    file.writelines([line_one, line_two, line_three])
    
# 演示使用 for 命令遍历文件的行
with open('myfile', 'r') as file:
    for line in file:
        print(line)
        print(line.endswith('\n'))
```



## Tuple（元组）

> 不可修改的列表，数据库的基本概念

**基本概念**

元组字的表达式与列表类似，区别在于使用圆括号而不是方括号。元组是*不可变*的列表，声明后不能修改。

语法上，省略圆括号依然会被识别为元组

```python
(2, 4, 6, 8)

('cat', 'mouse', 'dog')

(1, 3.14, 'a', True)

()  #（空元组）

0,2,3,5  # 如果输出此行结果是：（0，2，3，5），依然是元组
```

list 的部分函数也适用于 Tuple：

- `len()` 确定长度
- `in` 检查元素是否存在，`count` 元素数量计数

```python
y = (1, 1, 2, 3, 5, 8)
print(4 in y) #False
print(y.count(1)) #2
```

- `[]` 也可以对元组切片

```python
x = ('a', 'b', 'c', 'd', 'e')
print(x[2])
print(x[-1])
print(x[1:3]) # 切出的序列依然是元组
# c
# e
# ('b', 'c')
```

- `+` 指令合并元组

```python
x = (1, 2, 3)
y = (4, 5, 6)
z = x + y # 注意这会得到一个元组
print(z) # (1, 2, 3, 4, 5, 6)
```

以及：

- 使用 `for` 循环遍历元素
- 使用 `sum`、`all` 和 `any` 对适当类型的元素进行组合

- 但由于其不变性，一切修改指令都会报错，如赋值语句、append()、remove()、T.sort()。

**属性和用法**

- 元组可以被视为多维常量，其包含的各数值联系紧密。数值的顺序很重要不可以更改，改变后的元组和原来的不同，如 `('John', 'Smith')` 和 `('Smith', 'John')` 是完全不同的对象。
- 所以将元组视为一个单一的、复杂的对象，而不是一组较小对象的集合更为合理。这使得元组非常适合表示那些组成部分之间有紧密联系、且程序员很难独立改变其中某一方面的数据。



## Set（集合）

  > set 是一组无序且不重复的数据，就像数学中的集合概念。set 数据结构最大的作用就是去除重复的元素。

  **基本概念**

  集合的表达式与类似，只是使用花括号而不是方括号：

  - `{2, 4, 6, 8}`
  - `{'cat', 'mouse', 'dog'}`
  - `{1, 3.14, 'a', True}`
  - `set()` ：创建空集合
    - `{}`空花括号默认是字典，所以创建空集合时必须使用 `set()`

  **无序且唯一**

  - 由于它的无序性，集合不能像列表一样被索引

  ```python
  x = {'cat', 'mouse', 'dog'}
  print(x[0]) # 报错
  ```

  - 同样由于它的无序性，无法确定 Python 排列元素的顺序

  ```python
  vowels = {'a', 'e', 'i', 'o', 'u'}
  print(vowels)
  # {'e', 'i', 'a', 'o', 'u'}
  ```

  - 由于元素不会重复，包含多个重复元素时只有第一个保留，其余忽略

  ```python
  x = {'cat', 'mouse', 'dog', 'cat', 'cat'}
  print(x) # {'mouse', 'cat', 'dog'}
  ```

  **通过函数处理**

  - 可以通过 `len()` 获取长度、`in` 检查元素是否存在
  - 也可以通过 for 循环遍历，但如上所述，循环的顺序是不确定的

  ```python
  for vowel in {'a', 'e', 'i', 'o', 'u'}:
      print(vowel.upper()) # U O A E I（顺序不定）
  ```

**增加与删除**

- 添加单个元素

```python
vowels = set()
vowels.add('a')
vowels.add('e')
vowels.add('e') # 不会报错，只是不会被添加
print(vowels) # {'a', 'e'}
```

- 添加多个元素

```python
vowels = set()
vowels.update('a', 'e')
print(vowels) # {'e', 'a'}
```

- 删除元素

  可以使用集合的 `remove()` 或 `discard()` 方法删除元素。如果元素不在集合中，使用 `remove()` 会报错，但使用 `discard()` 不会：

```python
vowels = {'a', 'e', 'i', 'o', 'u'}
vowels.remove('a')
print(vowels)
vowels.discard('f') # 不会报错
print(vowels)
vowels.remove('f') # 会在此行报错
```

- 可以使用集合的 `clear()` 方法清空所有元素：

```python
vowels = {'a', 'e', 'i', 'o', 'u'}
vowels.clear()
print(vowels) # set()
```

  **多集合操作**

  - **并集**

  可以使用 `|` 运算符或 `union()` 方法获取两个集合的并集：

  ```python
  evens = {2, 4, 6, 8}
  primes = {2, 3, 5, 7}
  print(evens | primes)
  print(evens.union(primes))
  print(primes.union(evens))
  # {2, 3, 4, 5, 6, 7, 8} 2 重复仅保留一个
  ```

  - **交集**

  可以使用 `&` 运算符或 `intersection()` 方法获取两个集合的交集：

  ```python
  evens = {2, 4, 6, 8}
  primes = {2, 3, 5, 7}
  print(evens & primes)
  print(evens.intersection(primes))
  print(primes.intersection(evens))
  # {2}
  ```

  - **差集**

  可以使用 `-` 运算符或 `difference()` 方法获取两个集合的差集：

  ```python
  evens = {2, 4, 6, 8}
  primes = {2, 3, 5, 7}
  print(evens - primes)
  print(evens.difference(primes))
  print(primes - evens)
  print(primes.difference(evens))
  # {8, 4, 6}
  # {8, 4, 6}
  # {3, 5, 7}
  # {3, 5, 7}
  ```

  **集合相比于列表的特点**

  - 独有的集合操作指令 union / intersection 等
  - 保证存储的元素独一无二且无序
  - 基于哈希表（hash table）实现， 可以视为是只有键没有值的dict
    - 添加、删除、查找元素的平均时间复杂度为O(1)
    - **元素必须可哈希**：set 中的元素必须是不可变类型（数字、字符串、元组等），因为需要计算哈希值




## Dictionary（字典）

dict是另一种可变容器模型，且可存储任意类型对象。

- 字典的每个键值 (key => value) 对，用冒号 `:`分割，每个对之间用逗号 `,` 分割，整个字典包括在花括号 `{}` 中

```python
scores = {
	'Alice': 0,
	'Bob': 1,
	'Eve': 2,
	'Mallory': 3,
}
print(scores)# {'Alice': 0, 'Bob': 1, 'Eve': 2, 'Mallory': 3}
```

- 在Python3.7之后的版本中字典是有序的，之前版本是无序的
- 键必须是**可哈希的（hashable）**类型：数字、字符串、元组等，列表、字典、集合、可变元素构成的元组可以作为键值。
- 值可以是任意类型，键和数各自也不需要是同一种类型。不过好的编程习惯是保持类型一致。

```python
dictionary = {
    1: 'one',
    'two': 2, # Mixing key types is not good practice as it can lead to confusion
    3: 3
}

print(dictionary)
# {1: 'one', 'two': 2, 3: 3}
```

- **键必须是唯一不重复的**，但值则不必。（类似于数据库ER模型中的many-one relationship）
  - 如果存在重复的键值，只有最后一个会被保存
    

```python
scores = {
    'Alice': 1,
    'Bob': 1
}

print(scores)  # {Alice': 1,'Bob': 1}

scores = {
    'Alice': 0,
    'Alice': 1
}

print(scores)  # {Alice': 1}
```

- **索引**

通过键检索对应值。

```python
scores = {
	'Alice': 0,
	'Bob': 1,
	'Eve': 2,
	'Mallory': 3,
}
print(scores['Alice'])  # 0
```

- **更新数值**

与列表操作类似：

```python
scores = {
	'Alice': 0,
	'Bob': 1,
	'Eve': 2,
	'Mallory': 3,
}
scores['Bob'] = 900
scores['Alice'] += 1
print(scores)# {'Alice': 1, 'Bob': 900, 'Eve': 2, 'Mallory': 3}
```

- **更快更方便创建字典的方法**：构造函数 `dict()` 可以直接从键值对序列中构建字典

```python
>>> dict([('Runoob', 1), ('Google', 2), ('Taobao', 3)])
{'Runoob': 1, 'Google': 2, 'Taobao': 3}

>>> {x: x**2 for x in (2, 4, 6)}
{2: 4, 4: 16, 6: 36}

>>> dict(Runoob=1, Google=2, Taobao=3)
{'Runoob': 1, 'Google': 2, 'Taobao': 3}
```

**删除**

同样与列表类似：注意键值和数值会一同删掉

```python
scores = {
	'Alice': 0,
	'Bob': 1,
	'Eve': 2,
	'Mallory': 3,
}
del scores['Bob']
print(scores)# {'Alice': 0, 'Eve': 2, 'Mallory': 3}
```

**迭代**

与列表相同的方式： (只能打印键）

```python
scores = {
  'Alice': 0,
  'Bob': 1,
  'Eve': 2,
  'Mallory': 3,
}
for key in scores:
  print(key)

  #Alice
#Bob
#Eve
#Mallory
```

也可以通过`value()`函数打印值

```python
for x in thisdict.values():
  print(x)
```

使用`items()`函数同时打印键和值


```python
scores = {
	'Alice': 0,
	'Bob': 1,
	'Eve': 2,
	'Mallory': 3,
}
for key, value in scores.items():
	print(key, value)
#Alice 0
#Bob 1
#Eve 2
#Mallory 3
```

**比普通索引更好的获取字典值的方式**

使用`get()`函数获取值

```
dict.get(key[, value])
```

- key：字典中要查找的键。
- value：可选，指定键的值不存在时的默认值。

功能与与普通索引一样，返回键对应的值。不同之处是键不存在的话不会报错，返回默认值none或者设置的默认值

```python
tinydict = {'Name': 'Runoob', 'Age': 27}
print ("Age : %s" %  tinydict.get('Age')) # 27
print ("Sex : %s" %  tinydict.get('Sex')) # 没有设置 Sex，也没有设置默认的值，输出 None 
print ('Salary: %s' % tinydict.get('Salary', 0.0))# 没有设置 Salary，输出默认的值  0.0
```

对于嵌套字典的使用方法：

```python
tinydict = {'RUNOOB' : {'url' : 'www.runoob.com'}}

res = tinydict.get('RUNOOB', {}).get('url')
print("RUNOOB url 为 :  %s" % str(res)) # RUNOOB url 为 :  www.runoob.com
```

**字典的属性**

- 基于哈希表（hash table）实现，而且它的实现非常高效和精妙
  - 查找、插入、删除的平均时间复杂度都是 **O(1)**

- **在Python 3.6 之前：**使用传统的哈希表结构，不保留插入顺序，内存利用率相对较低
- **在Python 3.6+（尤其是 3.7 正式采用）**
  - 采用了紧凑的哈希表实现，内存占用减少 20-25%
  - 保留了插入顺序（在3.7 成为语言规范）
  - 迭代速度更快
- 列表、元组、集合代表一组数据，字典代表键和数据之间的映射关系，常用于需要不断调整索引值来对应两个列表的情况
- 多个键的值可以相同。若需要单键对应多值时，可以在键值对中使用列表作为值
- 以列表的索引作为键的情况下，列表也可视为字典，不过在增删元素时其索引值并不恒定。



## 转换数据结构

- 使用`list()`, `tuple()`, `set()` 函数在三种数据类型之间切换：

```python
# 列表转其他
x = [1, 1, 1, 2, 3, 4, 5]
print(tuple(x))
print(set(x))
#(1, 1, 1, 2, 3, 4, 5)
#{1, 2, 3, 4, 5}

# 集合转其他
x = { 1, 2, 3 }
print(list(x))
print(tuple(x))
#[1, 2, 3]
#(1, 2, 3)

# 元组转其他
x = (1, 2, 3)
print(list(x))
print(set(x))
#[1, 2, 3]
#{1, 2, 3}
```

- 将字典以列表形式打印时，仅会返回键。若想同时返回键值，使用`items()`函数：

```python
scores = {
	'Alice': 0,
	'Bob': 1,
	'Eve': 2,
	'Mallory': 3,
}

# Using the list() function will yield only keys
print(list(scores))
#['Alice', 'Bob', 'Eve', 'Mallory']

# Using the list() function on .items will yield the tuples
print(list(scores.items()))
#[('Alice', 0), ('Bob', 1), ('Eve', 2), ('Mallory', 3)]
```

- `dict()`函数可以将列表形式的键 - 值对转换为字典：

```python
# A list of tuples can also be converted to a dictionary
scores = [(1, 'A'), (2, 'B')]
scores_dict = dict(scores)

print(type(scores))
print(scores_dict)
print(type(scores_dict))
print(scores_dict.items())
#<class 'list'>
{1:'A',2:'B'}
#<class 'dict'>
#dict_items([(1, 'A'), (2, 'B')])
```



# 代码模块化

> 程序模块化可以将复杂的程序分解成小块，使其更易于理解、方便维护代码，包括易于隔离、修改问题代码。同时，利于代码重复使用，减少犯错机会、强调项目各部分的联系和整体设计、以及令更新代码更简单（只需要改一处）。
>
> Python提供多种促进程序模块化的结构：函数（function）、对象（objects）、库（libraries）。



## 函数（function）

### 基本使用

- **定义函数**

```python
def say_hello():
    print('Hello')

say_hello() # Hello
```

在一个函数内调用另一个函数时，被调用的函数会被执行运行。

- **添加参数**

```python
def say_hello(name):
	print('Hello,', name)
    
say_hello('James') # Hello, James
```

运行时输入的变量数要和定义的相同，否则会报错。

- **添加默认值**

```python
def say_hello(name = 'James'):
	print('Hello,', name)

say_hello() # 将使用默认值
say_hello('Sarah') # 将不使用默认值
# 输出
# Hello, James
# Hello, Sarah
```

```python
# 使用none类型标明是否有参数传入
def say_hello(name = None):
    if name is None:
        print('No name was provided')
    else:
        print('Hello,', name)

say_hello()
say_hello('Sarah')

# 输出
# No name was provided
# Hello, Sarah
```

无输入则默认输入是缺省值，防止报错。可以将默认值定义为 `None` 来标明是否有值输入。

注意尽可能不要将可变类型（如列表、字典）作为函数的默认参数，调用函数时可能会改变默认值。正确的方式是默认参数定义为 `None`，在函数中判断如果不给参数就将 `None` 替换为想要定义的值。

- **返回值**

```python
def sum(x, y):
    return x + y

print(sum(1, 2)) # 3
```

```python
def sum(x, y):
    return x + y
    print('Test') # return之后的语句将不会被执行
    
print(sum(1, 2)) # 3
```

注意 `return` 指令会终止函数块的运行，所以 `return` 之后的代码不会被执行。利用这个特性，可以在函数内将 `return` 放入 `if` 语句内来形成两种路径。

用逗号分隔可以返回多个值：

```python
def ends(string):
    first_char = string[0]
    last_char = string[-1]
    return first_char, last_char

print(ends('Australia')) # ('A', 'a')
print(ends('Australia')[0]) # A
print(ends('Australia')[1]) # a
```

- **多变量输入以及区分**

```python
# 常见的的传参方式，参数根据顺序对应
def divide(numerator, denominator, num_places):
	return round(numerator/denominator, num_places)

print(divide(5, 6, 3)) # 0.833
print(divide(3, 6, 5)) # 不同的结果：0.5
```

```python
# 关键字参数，标明输入的数据给到哪个变量，顺序不再重要：
def divide(numerator, denominator, num_places):
	return round(numerator/denominator, num_places)

print(divide(numerator = 5, denominator = 6, num_places = 3)) # 0.833
print(divide(num_places = 3, denominator = 6, numerator = 5)) # 相同的结果：0.833
```

- **多值输入（可变参数）**

```python
# 接收列表参数
def smallest(numbers):
    smallest = numbers[0]
    for n in numbers:
        if n < smallest:
            smallest = n
    return smallest

print(smallest([42, 12]))  # 传入列表
# 输出
# 12
# 2

# 接收可变参数
def smallest(*numbers):  # *表示可变参数，接收任意数量的位置参数
    smallest = numbers[0]  # numbers 实际上是一个元组
    for n in numbers:
        if n < smallest:
            smallest = n
    return smallest

print(smallest(42, 12))  # 直接传入多个参数
# 输出
# 12
# 2
```

- **pass占位**

`pass` 语句在函数中的用法与 `for`、`while` 中一致，用作占位符。

- **变量作用域**

函数内定义变量被称为**局部定义**，不会传递到函数外的**全局定义域**：

```python
x = 3 # 全局定义的 x

def my_func():
    x = 5 # 局部定义的 x - 对这个 x 的改变不会反映在函数外部
    
my_func() # 即使调用 my_func() 也不会改变全局的 x 变量
print(x) # 调用 print 打印全局的 x 变量

# 输出
# 3
```

上例中，即使变量名相同也不会互相影响。

如果想在函数外部使用并在函数内修改变量，可将其定义为函数的参数并使用 `return` 返回该值进行覆盖：

```python
x = 3

def my_func(y):  # y 是一个局部定义的变量
    return y+2   # 对 y 做出改变并将其作为返回值传回

x = my_func(x) # 这将更新全局定义的变量 x
print(x) # 5
```

- **嵌套函数**

可以在一个函数内定义另一个函数：

```python
def acronym(string):
    result = ''
    words = string.split(' ')
    def upper_first(string):
        return string[0].upper()
    for word in words:
        result += upper_first(word)
    return result

print(acronym('world health organisation')) # WHO
```

- 被嵌套的函数仅属于包含它的函数，无法被外部被调用。比如上例，`upper_first(string)` 无法在 `acronym(string)` 外被调用，会报错显示未定义。
- 但是外部定义的函数可以在另一个函数的定义内部被调用。比如上例，如果 `upper_first(string)` 在 `acronym(string)` 外部定义，则可以在 `acronym(string)` 内部使用定义好的 `upper_first(string)`。



### 递归

> 适用于不断重复，且每轮变量都与上次有关的操作。递归可以简化代码（维护简单），强调简单问题与所需解决问题的联系。

计算阶乘的普通方法（迭代）：

```python
def factorial(n):
	result = 1
	for x in range(1, n+1):
		result *= x
	return result

number = int(input('Enter a number: ')) # 必须将输入转换为整数
print('The factorial of', number, 'is', factorial(number))

# 输入：
# Enter a number: 7
# 输出：
# The factorial of 7 is 5040
```

但是由于每轮计算的值都与上次有关，可以使用更简单的递归方式：

```python
def factorial(n):
    if n == 1:   # 终止迭代的条件，别忘了！！！
        return 1
    else:
        return n * factorial(n-1) # 递归 - 函数调用自身

number = int(input('Enter a number: ')) # 必须将输入转换为整数
print('The factorial of', number, 'is', factorial(number))
```

- 递归的表达更简练容易写，不过递归内存花费大，可能在大规模循环时用尽栈内存导致程序停止运行。所以写递归语句注意表达正确，避免因缺乏终止条件导致死循环。
- 迭代的内存效率更高，一般不会出现次数过多停止的情况。但有些情况下，递归的操作不能很容易地通过迭代写出来。



### **匿名函数 (Lambda)**

> 有时你可能想定义一个函数而不给它命名。尤其适合只用一次的函数。

例：使用最后一个字母排序列表。常规方式：

```python
def last_letter(name):
    return name[-1]

names = ['Geoff', 'Kim', 'Louise', 'Tam', 'Helen']
names.sort(key=last_letter) # 使用上面定义的函数
print(names) # ['Louise', 'Geoff', 'Kim', 'Tam', 'Helen'] 

# 由于 Kim, Tam 尾字母相同，所以两者顺序不发生改变
```

另一种方式，在 `sort()` 内部定义使用 lambda 函数：

```python
names = ['Geoff', 'Kim', 'Louise', 'Tam', 'Helen']
names.sort(key=lambda name: name[-1]) # 不需要提前定义函数
print(names) # ['Louise', 'Geoff', 'Kim', 'Tam', 'Helen']
```

lambda 函数仅在 `sort` 内使用一次，省时省力。

**语法：**

```python
lambda 参数: 表达式
```

可以有多个参数：

```python
print((lambda a, b: a + b)(7,8)) # 15
```

可以直接赋值给变量：

```python
x = lambda a : a + 10
```



### 头等函数

函数也是对象，你可以像使用其他值（如数字、字符串、列表等）一样将它们作为值来传递和使用（First-Class Functions）。

函数作为参数使用：

```python
def add(x, y):
	return x + y

def subtract(x, y):
	return x - y

def apply(f, x, y):
	return f(x, y)

print(apply(add, 10, 1)) # 11
print(apply(subtract, 10, 1)) # 9
```

复合函数（高阶函数）：

```python
def add1(x):
	return x + 1

def subtract1(x):
	return x - 1

def compose(f, g):
	return lambda x: f(g(x)) # 高阶函数

add2 = compose(add1, add1)
print(add2(10)) # 12

do_nothing = compose(add1, subtract1)
print(do_nothing(10)) # 10
```



## 类与面向对象编程（class）

### 创建类与定义

类用于定义对象的集合，通过指定该类的每个对象应包含的属性（即字段和方法）来实现。你可以定义自己的类并创建这些类的实例。

- 他们的关系例如：
  - **类**：字符串（String）
  - **实例（对象）**：`'hello'`

**定义类**

- 你可以使用 `class` 语句及定义类属性和方法的代码块来定义一个类。
- 如果你不想定义任何属性或方法，可以使用 `pass` 作为占位符。

```python
class Person: # 定义 class 时，按惯例首字母应该大写
    first_name = None # 属于类变量，所有实例共享
    last_name = None
```

**创建实例（对象）**

- 定义类之后，你可以使用类的构造函数来创建它的实例。在上面的例子中，它是函数 `Person()`。
- 每一个实例都是一个对象，你可以修改它的属性：

```python
class Person:
    first_name = None
    last_name = None

person = Person() # 调用类的构造函数
print(person.first_name, person.last_name)
# None None

person.first_name = 'Brad' # 使用 '.' 来访问属性
person.last_name = 'Pitt'
print(person.first_name, person.last_name)
# Brad Pitt
```

**定义构造函数**

- 你可以通过在类代码块中创建特殊方法 `__init__` 来定义构造函数。
- 第一个参数必须始终命名为 `self`，它代表新构建的对象。可以通过常规方式添加任何其他构造函数参数。

```python
class Person:
    def __init__(self, first_name, last_name):
        self.first_name = first_name # self 后面的变量才是真正的属性变量，不是等号右侧传进来的参数
        self.last_name = last_name

person = Person('Brad', 'Pitt')
print(person.first_name, person.last_name) # Brad Pitt
```

### 类的方法与继承

**定义实例方法**

- 我们可以在类代码块中定义函数，然后可以在从该类创建的对象上调用这些函数。
- 我们定义的且属于该类的函数必须将 `self` 作为第一个参数，Python 会自动将其设置为当前实例。

```python
class Person:
    def __init__(self, first_name, last_name):
        self.first_name = first_name # 实例变量，加 self。属于实例自己
        self.last_name = last_name
        
    def full_name(self):
        return self.first_name + ' ' + self.last_name
        
    def reverse_name(self):
        return self.last_name + ', ' + self.first_name

person = Person('Brad', 'Pitt')
print(person.full_name())
print(person.reverse_name())
# Brad Pitt
# Pitt, Brad
```

**定义类方法**

- 有时你可能希望将方法添加到类本身，而不是类的实例中。这些被称为**类方法**。
- 可以通过从方法定义中省略 `self` 参数（即不与实例绑定），它提供了一种组织与类相关但不属于实例本身的方法的方式（注：规范的做法通常是使用 `@classmethod` 或 `@staticmethod`）。

```python
class MyClass:
    def myClassMethod():
        print('Hi from the class')
        
    def myInstanceMethod(self):
        print('Hi from the instance')
    
MyClass.myClassMethod()
MyClass().myInstanceMethod()
# Hi from the class
# Hi from the instance
```

**添加文档字符串 (Docstrings)**

- 本质是字符串，提供一串可以被程序或开发者读取的说明与注释。

```python
class Person:
    '''代表一个人（对类的多行注释文档）''' 
    def __init__(self, first_name, last_name):
        self.first_name = first_name
        self.last_name = last_name
        
    def full_name(self):
        '''返回 <first_name> <last_name>'''
        return self.first_name + ' ' + self.last_name
        
    def reverse_name(self):
        '''返回 <last_name>, <first_name>'''
        return self.last_name + ', ' + self.first_name
```

**继承**

- 在编写类时，我们不一定总是要从头开始。如果我们正在编写的类是我们已经编写的另一个类的特化版本，我们可以使用**继承**。
- 当一个类继承另一个类时：
  - 它继承并可以使用第一个类的所有属性和方法。
  - 原始的类被称为**父类**，新的类被称为**子类**。
  - 子类可以继承其父类的所有属性和方法，同时也可以定义自己的属性、方法，或覆盖重写父类的方法。

```python
class Person:
    def __init__(self, first_name, last_name):
        self.first_name = first_name
        self.last_name = last_name
        
    def full_name(self):
        return self.first_name + ' ' + self.last_name
        
    def reverse_name(self):
        return self.last_name + ', ' + self.first_name

class Employee(Person): # 括号内填写父类名称，即表示继承
    role = None
    
    def full_name(self): # 与父类函数同名，会覆盖（Override）掉父类函数的功能
        return self.first_name + ' ' + self.last_name + ', ' + str(self.role)

emp = Employee('John', 'Smith')
print(emp.full_name())
emp.role = 'Director'
print(emp.full_name())
print(emp.reverse_name())

e2 = Person('Abc', 'Def')
print(e2.full_name())

# 输出:
# John Smith, None
# John Smith, Director
# Smith, John
# Abc Def
```

### 类的特殊方法 

可以通过在类中定义特殊的内置方法（魔术方法，两端带有双下划线的方法）来定制类的各种行为。

**`__str__` 与 `__repr__`：字符串转换**

- `__str__()` 方法定义了对象在被当作字符串使用（如通过 `print()` 打印）时的返回值格式。
- `__repr__()` 方法是在对象需要被表示为程序员友好的内部字符串时被调用，例如在交互式终端中输出对象名或使用 `repr()` 函数时。
- 默认情况下，如果一个对象没有定义 `__str__()` 方法，那么在打印对象时会退而求其次调用 `__repr__()` 方法。如果两者都未定义，会输出其在内存中的地址。

```python
class Person:
    def __init__(self, first_name, last_name):
        self.first_name = first_name
        self.last_name = last_name
        
    def __str__(self):
        return self.first_name + ' ' + self.last_name

person = Person('Brad', 'Pitt')
print(person) # 自定义后打印结果：Brad Pitt
```

**比较运算符重载：`__eq__`, `__lt__`, `__le__`, `__ne__`, `__gt__`, `__ge__`**

可以将对象设定为支持直接通过等于 (`==`)、小于 (`<`)、小于等于 (`<=`)、不等于 (`!=`)、大于 (`>`) 以及大于等于 (`>=`) 来进行比较。

```python
class MyClass:
    def __init__(self, x):
        self.x = x
        
    def __eq__(self, other):
        return self.x == other.x
    
    def __ne__(self, other):
        return self.x != other.x
    
    def __lt__(self, other):
        print('lt called on', self, other)
        return self.x < other.x
    
    def __le__(self, other):
        return self.x <= other.x
    
    def __gt__(self, other):
        return self.x > other.x
    
    def __ge__(self, other):
        return self.x >= other.x
    
    def __str__(self):
        return 'MyClass<' + str(self.x) + '>'
    
x = MyClass(1)
y = MyClass(2)

print(x > y) # False
```

**`__bool__`：转换为布尔值**

如果你的类具有转换为布尔值的逻辑，你可以实现此方法。

```python
class MyClass:
    def __init__(self, x):
        self.x = x
    
    def __bool__(self):
        return self.x > 10
    
    def __str__(self):
        return 'MyClass<' + str(self.x) + '>'
    
x = MyClass(10)
y = MyClass(20)

if x: # x.x 是 10，并不大于 10，所以该项布尔值为 False
    print(x) # 不会输出任何东西
    
if y:
    print(y) # MyClass<20>
```

**`__len__`：获取长度**

如果对象需要支持 `len()` 内置函数的使用，可以实现 `__len__` 方法并要求其返回一个整数值。

```python
class Circle:
    def __init__(self, r, pi = 3.14):
        self.r = r
        self.pi = pi
        self.area = 0.0
        self.perimeter = 0.0
        self.compute_area()
        self.compute_perimeter()

    def compute_area(self):
        # 计算面积。必须传入 self，不再需要其他参数，因为初始化时已经传进来
        self.area = self.pi * self.r ** 2 

    def compute_perimeter(self):
        self.perimeter = self.pi * self.r * 2
        
    # 实现 len() 关键字的行为
    def __len__(self):
        return self.r * 2

    def __str__(self):
        return f"This circle circumference is {self.perimeter}"

    def __repr__(self):
        return f"<Circle radius {self.r}>"

Circle1 = Circle(2)
print(len(Circle1))  # 4
print(Circle1)  # This circle circumference is 12.56
```



## 引入模组

### 基本格式

```python
import math
print(math.floor(3.14)) # 3
```

上述方式不可以直接使用 `floor` 函数，必须是 `VAR.floor()`，除非：

```python
from math import floor
print(floor(3.14)) # 3

# 引入多个方法
from math import floor, ceil
print(floor(3.14)) # 3
print(ceil(3.14)) # 4 
# ceil：与 round、floor 相反——向上取整

# 引入所有方法并可以直接使用函数名
from math import *
print(floor(3.14))
print(ceil(3.14))
```

这样就可以直接使用方法了。

### 查看模组中可用的方法

使用 `dir()` 查看模组中所有可用的方法：

```python
import math
print(dir(math))
# ['__doc__', '__file__', '__loader__', '__name__', '__package__', '__spec__', 'acos', 'acosh', 'asin', 'asinh', 'atan', 'atan2', 'atanh', 'ceil', 'comb', 'copysign', 'cos', 'cosh', 'degrees', 'dist', 'e', 'erf', 'erfc', 'exp', 'expm1', 'fabs', 'factorial', 'floor', 'fmod', 'frexp', 'fsum', 'gamma', 'gcd', 'hypot', 'inf', 'isclose', 'isfinite', 'isinf', 'isnan', 'isqrt', 'lcm', 'ldexp', 'lgamma', 'log', 'log10', 'log1p', 'log2', 'modf', 'nan', 'nextafter', 'perm', 'pi', 'pow', 'prod', 'radians', 'remainder', 'sin', 'sinh', 'sqrt', 'tan', 'tanh', 'tau', 'trunc', 'ulp']
```

### 引入过程中重命名模组

```python
import numpy as np
```

### 引入自定义代码

> 在一个项目中引入其他 `.py` 文件

在引入一个文件时，文件中现存的函数会自动被执行！

为了在不同用途下都能很好地使用现有文件，Python 存在一个变量 `__name__`。

- 如果文件被直接运行，此变量被设置为 `'__main__'`。
- 如果被引入，被设置为引入项目的名称。

```python
# 被引入文件 my_library.py
def hello(): 
    print('除非调用 hello()，否则这行不会被打印')
    
if __name__ == '__main__': # 判断放在函数内进行，阻止变量成为全局变量
    print('当代码被直接执行时打印此行')
else:
    print('当代码被引入时打印此行')
    
print('这行总是会被打印')

# 引入文件 my_code.py
import my_library

print('完成')

# 直接运行 my_library.py 结果
# 当代码被直接执行时打印此行
# 这行总是会被打印

# 运行 my_code.py 结果
# 当代码被引入时打印此行
# 这行总是会被打印
# 完成
```

判断 `__name__` 的结果，以应用在不同场景。`__name__`在 Python 中约定为隐藏变量，不应该直接修改。



## Try...except 异常处理

> 💡 `try...except` 是 Python 为程序员提供处理异常的一种措施，Python 会捕获到 `try` 中的异常，并且当 `try` 中某一行出现异常后，后面的代码将不会再被执行；而是直接调用 `except` 中的代码。这样做能增强程序代码健壮性。
>
> 💡 代码健壮性体现在：程序是否有完备的异常处理，能够保证在程序运行时遇到非法输入，系统崩溃，突然断网等意外时可以给出对应的错误提示，使程序正常退出。

### 语法与执行过程

```python
try:
	# 可能出现异常的代码
except (Error1, Error2, Error3, ...) as e:
	# 处理异常的代码
except [Exception]:
	# 处理异常的代码

# -> Error: 异常类型，一个 except 代码块可以同时处理多种异常类型
# -> Exception : 表示所有异常类型，一般用在最后一个 except 块中
# 注意 except 和 except Exception 的作用是一样的，都是处理所有的异常类型
```

出现异常时，Python 会自动寻找最近的异常处理器（exception handler）。

示例：

```python
try:
    print(ss)
except (ZeroDivisionError, NameError) as e:
    print('出现了除 0 错误和访问未声明变量错误中的一种')
except:
    print('其他错误类型')

# 输出结果
# 出现了除 0 错误和访问未声明变量错误中的一种
```

```python
# 处理多个错误
for x in range(2):
	try:
		if x == 0:
			int('string')
		else:
			1 / 0
			
	except ValueError:
		print('捕获到 ValueError')
		
	except ZeroDivisionError:
		print('除以 0 错误')

# 输出结果:
# 捕获到 ValueError
# 除以 0 错误
```

如果不设定错误类型，Python 会抓任意种类的错误。
这样做时应该非常小心，因为意外的编程错误可能被静默消除掉，无法发觉。

### raise 命令

> 作为一般规则，你的程序应该“尽早失败，并大声报错”。

使用这个指令直接产生一个错误从而可以直接跳转到 `except`。

可以插到 `try` 代码块下用于验证其他条件：

```python
while True:
    try:
        nb_of_games = int(input('我应该模拟多少场比赛？ '))
        if nb_of_games <= 0:
            raise ValueError # 增加一个条件，如果不为正整数则产生 ValueError
        print('好的，马上照做！')
        break
    except ValueError:
        print('你的输入不正确，请重试。')
```

可以后接一串字符作为变量，效果如下：

```python
raise ValueError('数字必须大于 0')

# --
# Traceback (most recent call last):
#   File "/home/main.py", line 1, in <module>
#     raise ValueError('数字必须大于 0')
# ValueError: 数字必须大于 0
```

### 异常类型查看

想看异常的详细信息，有四种方法：

1. `e.args` : 返回异常信息，元组
2. `str(e)`：返回异常信息，字符串
3. `repr(e)`：返回异常类型，异常信息
4. 直接打印 `e`

```python
try:
    print(ss)
except Exception as e:
    print(e.args)  # ("name 'ss' is not defined",)
    print(str(e))  # name 'ss' is not defined
    print(repr(e))  # NameError("name 'ss' is not defined")
    print(e)  # name 'ss' is not defined
```

### try...except...else

`try...except...else` 的使用和 `try...except` 相同，只不过多了 `else` 代码，`else` 中的代码只有当 `try` 中的代码块没有发现异常的时候才会调用。

`else` 要和 `try...except` 配合使用，如果使用了 `else`，则代码中不能没有 `except`，否则会报错。

```python
a = 1
while True:
    b = int(input('请输入除数：'))
    try:
        n = a / b
    except Exception:
        print('出现异常')
    else:
        print('程序正常执行')
        print(n)

# 输出结果
# 请输入除数：0
# 出现异常
# 请输入除数：1
# 程序正常执行
# 1.0
# 请输入除数：2
# 程序正常执行
# 0.5
```

### try...except...finally

`finally` 的功能：不管 `try` 中的代码是否有异常，最终都会调用 `finally` 中的代码。

`finally` 可以结合 `try...except`，`try...except...else` 使用，也可以仅有 `try` 和 `finally`。

```python
a = 1
b = 0
try:
    a / b
finally:
    print('finally 执行')

# 输出结果
# finally 执行
# Traceback (most recent call last):
#   File "e:\code\python\py_study\tt.py", line 4, in <module>
#     a/b
# ZeroDivisionError: division by zero
```

由于没有 `except` 处理错误，Python 会抛出异常，但是你会发现，Python 在抛出异常之前先执行 `finally` 中的代码。

最后，还需要注意一点的是，**一定要避免在 `finally` 中编写 `return`，`raise` 等会终止函数的语句**。



# Professor Martin

## W1 生成器、迭代器、布尔值数值

<aside>
💡 模拟图灵机(Turing machines)涉及的知识
</aside>

1.**生成器（generator expression）**

```python
(str(symbol) for symbol in tape)
# <generator object <genexpr> at 0x10fe900b0>
```

生成器表达式是一个潜在的元素序列，使用next检索下一项，直到遇到StopIteration exception

```python
E = (str(symbol) for symbol in tape)
next(E)
next(E)
```

使用list()后台呼叫next()直到StopIteration exception出现，自然构成一个列表

```python
list(str(symbol) for symbol in tape)
# ['0', '0', '1', '1', '1', '0']
```

**2.迭代器**

Open()返回一个迭代器，即一个与生成器表达式相同类型的对象，可以对其使用next()。本质上，readline()只是next()的另一种语法。最好使用for循环来处理这个迭代器

```python
with open('division_by_2.txt') as TM_program_file:
	next(TM_program_file)
	next(TM_program_file)
	next(TM_program_file)
	next(TM_program_file)

with open('division_by_2.txt') as TM_program_file:
	for line in TM_program_file:
		print(line)
```

需要注意的是，迭代器生成的每一行都会产生换行符，打印的时候需处理否则有多余空行。

**3.布尔值数值**

布尔值为真则数值为1

```python
>>>direction = 'R'
>>> direction == 'R'
>>> 2 * (direction == 'R') - 1

# True
# 1
```

## W2  随机、迭代器、格式化打印

<aside>
💡 模拟蒙特霍尔问题(Monty Hall problem)中涉及到的一些有用的函数

</aside>

1.**istitle()函数**

检查一个字符串中**所有单词**的第一个字母是否为大写：

```python
'Y'.istitle()
'Yes'.istitle()
'Yes_'.istitle()
'Yes_12_'.istitle()
'yes'.istitle()
'yEs'.istitle()
'Yes, by all means, yes!'.istitle() # 字符串中有的单词不是大写，所以F
#前4个T，后3个F
```

2.**randrange() function**

It allows one to randomly generate a number between 0 and the number n provided as argument, with 0 included and n excluded.

```python
# Randomly returns one of 0, 1 or 2
randrange(3)
```

3.**choice() function**

It randomly generates a number in a range you set, when working woth list it can returns the member of the list with that index.

```python
from random import choice
print(choice(range(6))) #0-5之间随机给数

list='abcsdfq'
print(list[choice(range(7))])# 随机从字符串里拿字母
```

4.**iter()函数**

range()返回一个迭代器

```python
a = [3,4,5,6,7]
b = iter(a)
print(b)
for i in b:
    print(i) #34567

a=[1,2,3]
it=iter(a) #创建迭代器对象
print(next(it))  #输出迭代器下一项
print(next(it))  #输出迭代器下一项
print(next(it))  #输出迭代器下一项
#123
```

5.**格式化输出**

- print字符串前面加f表示格式化字符串，加f后可以在字符串里面使用 ’{}‘ 括起来的变量和表达式，如果字符串里面没有表达式，那么前面加不加f输出应该都一样
- 可以与三重双引号配合使用
  
    ```python
    name = "Alice"
    age = 25
    
    message = f"""
    Hello, {name}!
    You are {age} years old.
    """
    ```
    
- 另一格式见示例
    - 括号内加数字可以给变量编号：{1}，{2}，可用于调换位置

```python
x = 10
u = 4.5
v = 10
print(f'x is equal to {x}.'
' That is not all: '
f'{u} divided by {v} equals {u / v}.'
)
#x is equal to 10. That is not all: 4.5 divided by 10 equals 0.45.
```

变量后+小数点+位数+f  可以控制float输出位数

```python
# 简介用法
print(f'{fahrenheit:10}\t{celsius:7.1f}')
# {:10d} or {:10}: fahrenheit as a decimal number in a field of width 10.
# {:7.1f}: celsius as a floating point number in a field of width 7 with 1 digit after the decimal point.
----------
num = 123
print(f"整数是: {numb:0{10}}" #整数是0000000123 / 位数前加了0就自动补0
# 另一种写法
print(f"整数是:{num:010}") 

# 老版本用法（python2.x)
print("xxxxxx{0}xxxxxx{1}xxxxxxxx".format("xx",18)
print("xxxxxx{name}xxxxxx{age}xxxxxxxx".format(name="xx",age = 18)
```

```python
x = 123 / 321
y = 12
print(f'{x}')
print(f'{y:10d}') #{:10d} or {:10}:as a decimal number in a field of width 10.
print(f'{x:.0f}')
print(f'{x:.1f}')
print(f'{x:.2f}')
print(f'{x:.3f}')

#0.38317757009345793
#       12
#0
#0.4
#0.38
#0.383
```

格式化不单能在输出中使用，在eval中也可用

```python

the_input = eval(f'[{input("or a nonempty list of strictly positive integers: ")}]')
#input [2, 4, 8, 16, 32]
# the_input >>> [[2, 4, 8, 16, 32]] 类型是列表
```

## W3  divmod()取数、GCD、*解包打包

**1.divmod()**

—把一个三位数按个、十、百位分开的最快方法

取百位数字，和余数

```python
a, b = divmod(n, 100) #分别返回商和余数
```

取十位数字和个位数字

```python
>>> c,d = divmod(435,10)
>>> c, d
(43, 5)
```

**2.GCD函数**

隶属于math模块，取最大公约数

```python
>>> from math import gcd
>>> gcd(1234541976, 99999900000)
24
```

**3.‘*’在解包和打包中的妙用**

解包：

直接把一个两元素元组作为参数给一个需要2个参数的函数会报错，在元组前加一个星号可以将元组解包

```python
def f(a,b):
    return a + b
a = 4,5
print(f(*a)) # 9
```

打包：

在函数定义时变量前加一个星号

```python
def f(*x):
    return x * 3

f(1)
>>> (1,1,1)
```

## W4  埃氏筛，round(), 迭代器, chain(), **prematation**

**1.埃氏筛**

要得到自然数n以内的全部素数，必须把不大于根号n的所有素数的倍数剔除，剩下的就是素数。

推导：

（黄色部分）所以，如果n可以被一个数整除，那么其中一个数一定小于等于n开方，另一个大于等于n的开方。如果n本身是素数，那么这两个数就是1和n本身。

那么最简单的试除法：

```python
def is_prime(x):
        for i in range(2, int(sqrt(x))+1):
            if x % i == 0:
                return False
        return True
```

埃氏筛演示：

```python
def sieve_of_primes_up_to(n):
    sieve = [True] * (n + 1)  # 筛子
    for p in range(2, round(sqrt(n)) + 1):  # 只需要筛到n的平方根+1
        if sieve[p]:
            for i in range(p * p, n + 1, p):  # p的平方开始筛
                sieve[i] = False
    return sieve
```

**2.round()函数**

对浮点数四舍五入，遇到0.5时取最近的偶数整数

```python
# 2.1到3.0的round结果
2.1 2
2.2 2
2.3 2
2.4 2
2.5 2 # 取2
2.6 3
2.7 3
2.8 3
2.9 3
3.0 3

#3.1到4.0的round结果
3.1 3
3.2 3
3.3 3
3.4 3
3.5 4 # 取4
3.6 4
3.7 4
3.8 4
3.9 4
4.0 4
```

与之相对的是，int()不管小数位是几，仅保留整数位（2.9→2)

**3.迭代器（生成器表达）**

这是可迭代对象，下方代码中2个序列被处理

```python
sieve = [True, True, True, True, False, True, False, True, False]
# A list created from sieve thanks to a list comprehension.
# sieve has been scanned from beginning to end to create primes.

primes = [i for i in range(2, len(sieve)) if sieve[i]]
primes  # [2, 3, 5, 7]
# An iterator is created from primes, to generate all members of primes
# and print them out.
# So eventually, two sequences will have been processed.

for e in primes:
	print(e, end=' ')
```

这是生成器表达，只有一个序列被处理，效率更高

```python
sieve = [True, True, True, True, False, True, False, True, False]
# A generator expression defined from sieve.
# sieve has not been scanned from beginning to end to create primes;
# primes is a mechanism to generate some numbers from sieve.

primes = (i for i in range(2, len(sieve)) if sieve[i])
primes  # <generator object <genexpr> at 0x10dab9970>
# The mechanism is activated as the for loop is executed.
# As an effect, sieve is scanned from beginning to end,
# numbers are generated and printed out on the fly.
# So eventually, only one sequence will have been processed.

for e in primes:
	print(e, end=' ')
```

**4.chain（）函数**

合并两个迭代器

```python
# Providing as argument to list() an iterator created from two iterators
list(chain(iter(range(2)), (i for i in [10, 20, 30])))

# Providing as argument to list() an iterator created from one iterator
# and one iterable that is not an iterator
list(chain(range(2), (i for i in [10, 20, 30])))

# Providing as argument to list() an iterator created from two iterables
# that are not iterators
list(chain(range(2), [10, 20, 30]))

[26]: [0, 1, 10, 20, 30]
[26]: [0, 1, 10, 20, 30]
[26]: [0, 1, 10, 20, 30]
```

**5.prematation函数**

来自itertool模块，会给出列表、集合中所有元素的排列组合

```python
import itertools
print(list(itertools.permutations([1,2,3])), len(list(itertools.permutations({1,2,3}))))
# [(1, 2, 3), (1, 3, 2), (2, 1, 3), (2, 3, 1), (3, 1, 2), (3, 2, 1)] 6
```

6.**defaultdict实例**

允许指定一个默认的值类型，以便在访问字典中不存在的键时返回默认值而不是引发**`KeyError`**异常

```python
from collections import defaultdict

s = 'abracadabra'
d = defaultdict(int)

for c in s:
    d[c] += 1

print(d)
# 输出：defaultdict(<class 'int'>, {'a': 5, 'b': 2, 'r': 2, 'c': 1, 'd': 1})
```

## W5 哈希值

**哈希函数**

**`hash()`** 函数的主要应用是在数据存储和查找方面。在 Python 中，字典和集合都是基于哈希表实现的，所以 **`hash()`** 函数被广泛地用于字典和集合中的键值对的存储和查找。它可以将任意长度的输入（比如字符串和元组）转换为一个固定长度的哈希值，这个哈希值可以用于快速比较和查找。

另外， **`hash()`** 函数也常用于密码学中，比如将密码哈希化之后再存储到数据库中，可以提高安全性，防止密码被直接存储到数据库中，降低被攻击的风险
