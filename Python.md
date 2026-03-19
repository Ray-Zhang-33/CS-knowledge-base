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



## 2.Object types

- **Integer (int)**
  
    A whole number, positive or negative, including zero (i.e. ..., -2, -1, 0, 1, 2, ...).
    
- **Floating-point number (float)**
A positive or negative number, not necessarily whole, including zero (e.g. 3.14, -0.12, 89.56473).
- **String (str)**
A sequence of characters (e.g. 'Hello', 'we34t&2*').  Used to store text.
- **Boolean (bool)**
A truth value, either true or false.
- **List (list)**
An ordered container of objects.
- **Tuple (tuple)**
  
    An immutable list (i.e. one that cannot be changed).
    
- **Set (set)**
  
    An unordered container of unique objects.
    
- **Dictionary (dict)**
A set of key-object pairs.
- **Function**
A piece of code that can be run by calling it.
- **Class**
A user-defined type of object.
- **none**
  
    the absence of an object
    

## 3.Basic **Expressions**

- Objects can change its type without any operation.

```python
message = 'Hello there'
message = 3.14
message = True
```

- String literals: `'Hello'`, `"Goodbye"` (you can use single or double quotes, they are same but they must match)
- If you change the object a variable is assigned to, it does not affect other variables that were assigned to the original object.

```python
message = 'Hello there'
new_message = message
print(new_message) # Hello there
message = 'Goodbye'
print(new_message) # Hello there
```

- If you want to introduce a variable without giving it a value then you can assign it the `None`
 object.

```python
var = None
print(var) # None
```

- You can also assign values to multiple variables at the same time.

```python
hello, goodbye = 'Hello', 'Goodbye'
print(hello) # Hello
print(goodbye) # Goodbye
```

- When naming variables the first character cannot be a digit.
- variables names are *case sensitive. (e.g.*`Message` not equal to `message`)

- **Choose object type**
  
    Use the functions int(), float(), str(), bool(), list(), tuple(), set(), and dict(). 
    

```python
var = float(1) # var refers to the floating point number 1.0
print(var, type(var)) # 1.0 <class 'float'>

number = input('Enter a number: ') # number will be a string
number = int(input('Enter a number: ')) # number will be an integer
number = float(input('Enter a number: ')) # number will be a float

var = 2 # var refer to the integer 2, by default
var = float(var) # var now refers to the floating-point number 2.0
var = str(var) # var now refers to the string '2.0'
```

- when it operates on a floating-point number the `int()` function truncates all decimal places（see code below) .
- Note that the python input function takes input as a 'string', If the string you input which convert to int does contain any non-digit character (other than 0-9 digits) including dot ('.'), it will fail and report error.

```python
print(int(1.9)) # 1
print(int(-2.6)) # -2

fahrenheit = Celsius*9/5 + 32 # example output : 32.0
fahrenheit = int (fahrenheit) # example output : 32
```

- ***constant***
  
    It is conventional to indicate this by naming it using all capital letters, with underscores separating the words, e.g. `MAX_INT.`
    

```python
HOURS_PER_DAY = 24
MINUTES_PER_HOUR = 60
```

## 4.Number operation

- You can add, subtract, multiply, divide numbers by using the *operators* `+` , `-` , `*` , `/`, respectively, and combinations of them.
- You can raise one number to the **power** of another number by using the *exponentiation operator* `**` .

```python
print(10**2) # 10 to the power 2 (100)
print(2**3)  # 2 to the power 3 (8)
# 还可以通过指数运算来开方
print(25 ** 0.5) # 5.0
```

- By using the *integer division operator* `//` ，执行除运算后舍弃所有浮点数，仅保留整数位 （俗称地板除法）。但是如果操作数中包含浮点数则返回浮点数
    - 可以利用这个特性在程序中截取整数部分

```python
print(10//3) # 10 divided by 3 and rounded down (3)
print(-10//3) # -10 divided by 3 and rounded down (-4)
4.0//2 #2.0
```

- (取余数）Divide one number by another number and get the remainder by using the *modulus operator* `%` .

```python
print(10 % 3) # The remainder when 10 is divided by 3 (1)
```

**Order of operations**

1. `**`
2. `*` `/` `//` `%`
3. `+` `-`

**Augmented assignment operators**

- `x += 2` is equivalent to `x = x + 2`
- `x -= 2` is equivalent to `x = x - 2`
- `x *= 2` is equivalent to `x = x * 2`
- `x /= 2` is equivalent to `x = x / 2`
- `x //= 2` is equivalent to `x = x // 2`
- `x %= 2` is equivalent to `x = x % 2`

**Comparing numbers**

- `num1 == num2` is `True` if the value of `num1` **equals** the value of `num2`, otherwise it is `False`
- `num1 is num2` is `True` if the value of `num1` **equals** the value of `num2`, and `num1` and `num2` **have the same type**, otherwise it is `False`
- `num1 != num2` is `True` if the value of `num1` **does not equal** the value of `num2`, otherwise it is `False`
- `num1 is not num2` is `True` if the value of `num1` **does not** **equal** the value of `num2`, or `num1` and `num2` **have different types**, otherwise it is `False`
- `num1 < num2` is `True` if the value of `num1` **is less than** the value of `num2`, otherwise it is `False`
- `num1 <= num2` is `True` if the value of `num1` **is less than or equal to** the value of `num2`, otherwise it is `False`
- `num1 > num2` is `True` if the value of `num1` **is greater than** the value of `num2`, otherwise it is `False`
- `num1 >= num2` is `True` if the value of `num1` **is greater than or equal to** the value of `num2`, otherwise it is `False`

**Floating-point numbers comparation**

When you compare floating point numbers using `==` or  `!=` you should always round them float to a specified precision, using the `round()`function: `round(x, n)`rounds the value of `x`to n decimal places.

```python
print(round(0.1 + 0.2, 1) == round(0.3, 1)) # True
```

the `round()`function implements [round half to even](https://en.wikipedia.org/wiki/Rounding#Round_half_to_even). 四舍五入，遇到0.5的情况时取最近的偶数整数

```python
print(round(4.5,0)) # 4.0
print(round(5.5,0)) # 6.0
print(round(-4.5,0)) # -4.0
print(round(-5.5,0)) # -6.0
```

**Numeric functions**

Python has the functions `int()`, `float()`,  `abs()`, `pow()`, `round()` that you can use to manipulate numbers.

```python
print(int('3') + float('2.0')) # Convert strings to numbers and add them
print(abs(-5)) # Absolute value of -5
print(pow(2, 4)) # 2 to the power of 4.  This is the same as **
print(round(3.567, 2)) # Round 3.567 to 2 decimal places
5.0
5
16
3.57
```

**进制转换**

- 十进制转其他——调用进制函数

```python
print(bin(10))#0b1010
print(oct(100))#0o144
print(hex(1033))#0x409

E = '0256'
E = oct(int(code))#0o400
```

- 其他进制转十进制——使用int()函数

```python
#二进制转十进制
s = '1001'
print(int(s,2)) #9
#八进制转十进制
s = '1001'
print(int(s,8)) #513
```

**最大最小值函数min(), max()**

第三条思路是很有用的字典操作，与zip()函数综合应用

```python
# 常规用法,对可迭代对象求最小值
a = min(1, 2, 3)
print(a)

b = [1, 2, 3]
res = min(b)
print(res)

# 当第二参数key不为空时,以key的函数对象为依据进行判断
a = [1, 2, 3, -4]
res1 = min(a)
res2 = min(a, key=lambda x: abs(x))
print(res1)
print(res2)
# 输出结果-4    1

# 对字典进行数据操作时,默认只会对key,而不是value,
#若是想求得字典中值最大的那组数据需要先用zip函数进行翻转
dict = {1: 'c', 2: 'b', 3: 'a'}
min_dict1 = min(dict)
min_dict = min(zip(dict.values(), dict.keys()))
print(min_dict1)
print(min_dict)

# 输出结果1    ('a', 3)
```

## 5.Things about string

- Python does not separate `' '`  and `" "` , they are same in output.
    - You can avoid having to escape single quote marks by enclosing the whole string in double quotes. Similarly, you can avoid having to escape double quote marks by enclosing the whole string in single quotes.
      
        ```python
        print("Penny's dog") # Penny's dog
        print('Penny said, "This is my dog".') # Penny said, "This is my dog".
        ```
    
- **Escape :** Prefixing them with a backsting literal that contains quote marks or other special characters as syntactical elements.

```python
print('Penny\'s dog') 
# Penny's dog

print('This is one line.\nThis is a second line')
# This is one line.
# This is a second line

print('Here\tThere') # \t equals 4 whiltespaces, it also called 'tab'
#Here    There
```

- you can also use triple quotes to create a new line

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

Tips: It keeps  the formation of characters inside quotes, and single quotes work as well.

```python
print('''line1
line2
   line3''')
#line1
#line2
#   line3
```

S**tring operation**

You can also use some numerical action such as `+` ,  `*` , `+=` with string.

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

**Comparing strings**

- `str1 == str2` is `True` if `str1` and `str2` are the same sequence of characters, otherwise it is `False`
- `str1 != str2` is `True` if `str1` and `str2` are not the same sequence of characters, otherwise it is `False`
- `str1 in str2` is `True` if `str1` appears as a substring in `str2`, otherwise it is `False`
- `str1 not in str2` is `True` if `str1` does not appear as a substring in `str2`, otherwise it is `False`
- `str1 < str2` is `True` if `str1` **is lexicographically less than** (i.e. would appear earlier in the dictionary) the value of `str2`, otherwise it is `False`
- Similarly we have `str1 <= str2`, `str1 > str2`, and `str1 >= str2`

```python
print('fish' in 'selfishness') # True
print('fine' in 'selfishness') # false
print('AA' < 'AB') # Ture
print('A' < 'AA') # True
```

**String functions**

- `str()`function: to convert a non-string object into a string.

```python
num = 3
message = str(num*num)
print(message) # 9
print(type(message)) # <class 'str'>
```

- `len()`function: to find the length of a string.

```python
print(len('abcde')) # 5
```

- **字符串查找**
    1. `str.find()`
       
        ```python
        str.find(sub,start,end)
        ```
        
        `str.find(“an”)`返回子字符串`an`的最低索引，如果没有找到子字符串，它将返回-1
        
        搜索的字符串必须是紧挨着的字符，有间隔搜不到
        
    2. `str.rfind()`
       
        ```python
        str.rfind(sub,start,end)
        ```
        
        `str.rfind()`返回在`slice s[start:end]`找到子字符串`sub`的字符串中的最高索引。 如果找不到该子项，则返回`-1`。 `start`和`end`是可选参数。
        
    3. `str.index()`
       
        与`find()`类似， `str.index()`返回字符串中找到的子字符串的最低索引。当找不到子字符串时，它将引发`ValueError`。
        
    4. `str.rindex()`
       
        与`find()`类似， `str.rindex()`返回在字符串中找到的子字符串的最高索引。 当找不到子字符串时，它将引发`ValueError`。
        
    5. `re.search()`
       
        ```python
        re.search(pattern, string, flags=0)
        ```
        
        扫描字符串以查找正则表达式模式产生匹配项的第一个位置，然后返回相应的匹配对象。 如果字符串中没有位置与模式匹配，则返回`None`否则，返回`None。`请注意，这不同于在字符串中的某个位置找到零长度匹配。
        
        ```python
        import re
        string = 'banana'
        pattern = 'no'
        match=(re.search(pattern, string))# Returns match objectprint (match)
        #Output: None
        ```
        
        实例化的匹配结果可以调用.start(), .end(), .span()来获得匹配的开始和结束索引
        

- **字符串替换**
  
    ```python
    str.replace(old, new, [count])
    ```
    
    返回字符串的副本，其中出现的所有子字符串 *old*都将被替换为 *new*。 如果给出了可选数 *count*
    ，则只替换前 *count* 次出现。
    
    **注意原字符串并未更改，仅生成了一个更改后的实例**
    

**More string functions**

- `str.capitalize()` - Returns `str` with the first character uppercase and the rest lowercase
- `str.count()` - Returns the number of times a specified value occurs in `str`
- `str.endswith()` - Returns true if `str` ends with the specified value
- `str.find()` - Searches `str` for a specified value and returns the index at which it is first found (or -1 if it was not found)
- `str.format()` - Returns `str` formatted as specified
- `str.isalpha()` - Returns true if all characters in `str` are from the alphabet
- `str.isdigit()` - Returns true if all characters in `str` are digits
- `str.islower()` - Returns true if all characters in `str` are lower case
- `str.isspace()` - Returns true if all characters in `str`are whitespace characters (i.e. space, tab, or new line)
- `str.isupper()` - Returns true if all characters in `str` are upper case
- `str.lower()` - Returns `str` converted to lower case（**所有的**大写字母都将被转换成小写字母）
- `str.strip()` - Returns `str` with whitespace stripped from the left end
- `str.replace(old, new)` - Returns `str` with `old` replaced by `new`
- `str.rfind()` - Searches `str` for a specified value and returns the index at which it is last found (or -1 if it was not found)
- `str.rstrip()` - Returns `str` with whitespace stripped from the right end
- `str.split()` - Splits `str` using a specified delimiter and returns the result as a list
- `str.startswith()` - Returns true if `str` starts with the specified value
- `str.strip()` - Returns `str` with whitespace stripped from both ends
- `str.title()` - Returns `str` with the first character of each word in upper case
- `str.upper()` - Returns `str` with every character in upper case

## 6.**Booleans in Python**

Example:

```python
print(3<5 and'a'<'b' ) # True
print((3<5) or (1+1==3)) # True

guess = int(input('Enter a number: '))
print('Your number is between 2 and 5?')
print(guess>2 and guess<5)
```

```python
print(bool('')) #F 空字符串布林值为False
print(bool(' ')) #T ，只要有内容即为True，比如空格
print(bool('abc')) #T 
print(bool('0')) #F 0以外的数值为True
```

## 7.**If statements**

The syntax for an if statement is:

```python
if # <expression>:
	# <statement(s)>  
else # <expression>:
	# <statement(s)>  

if # <expression>:
	# <statement(s)>  
elif # <expression>: # short for else if
	# <statement(s)> 
```

Indentations are necessary for the body and you can use either the tab character or the space character to create the indentation. The way you create it must be consistent otherwise Python will issue an error.

```python
# wrong example
if True:
	print('Hello') # Indentation using a tab
  print('Hello') # Indentation using 4 spaces
   print('Hello') # Indentation using 5 spaces
```

Tip: 

1. It is standard to use 4 spaces for indentation.

2. The statement block after `if` must contain at least one statement. It is common use the `pass` statement as a placeholder for unfinished code - it is a statement that does nothing.

```python
if True:
	pass # There must be at least one statement in the body
```

3. If you introduce a variable inside the block of an if statement then that variable will only be defined if the block is executed. This might cause you some unexpected errors.

4.  If you only have one statement in an `if` body then you can put it on the same line as the header. The same applies to `elif`and `else`. Don’t miss colon (”:”) .

```python
number = int(input('What is your favourite number? '))
if number == 42: print('That is my favourite number too!')
elif number == 21: print('That is my second favourite number')
else: print('That is neither of my favourite numbers.')
```

## 8.**While statements**

example:

```python
string = 'The quick brown fox jumped over the lazy dog'
occurrences = 0
i = 0
while i < len(string):
    if string[i] == 'e':
        occurrences += 1
            i += 1
print("The letter 'e' occurs", occurrences, "times") # The letter 'e' occurs 4 times
```

- You can use a `continue`statement to skip to the next iteration of a loop. (Skip next lines of code once and continue iterate)
- You can use a `break`statement to break out of a loop entirely.
- You can also use the `pass` in while statements.

**while - else:**

```python
while condition:
	statement
	break
else:
	statement
```

与for - else一致，没有跳出就执行else中的语句。

## 9.For statements

```python
For 'Var' in [sequence]:
	# code block
```

[sequence]可以是数字和字符串。

range函数参考列表章节。

**规避查重**

```python
for i in rang(n):
for i in (iterable item):
# 以上是两种不同的语法，占用内存也不同，可用于规避代码查重问题
# for语句也可以改成while解决查重，但是while语句不一定能改成for语句
```

**for - else：**

当for循环正常执行完后执行else，如果中途break(注意continue算执行完了，不执行else）就不会执行else里的语句

```python
for n in range(10, 20):
	for i in range(2, n):
		if n % i == 0:
			break
	else:
		print(f'{n} 是一个质数')
```

## 10.**Working with files**

- The Python [`open`](https://docs.python.org/3/library/functions.html#open) function returns a file object that represents the file that we have opened.
- We are expected to close files after opening them.

```python
# Open a file for writing
f = open('myfile', 'w')

# Write to the file
f.write('some text')

# Close the file after we are done
f.close()

# Open the file again for reading
f = open('myfile', 'r')

# read returns all the data in the file
data = f.read()

# Close the file after we are done
f.close()

print(data)
```

- Two most commonly used parameters
    - Filename
      
        open的第一个，也是唯一必须的参数是要打开的文件的名称。可以以绝对文件名或相对文件名的形式给出。如果以相对文件名的形式给出，则它相对于Python所执行的目录——在这种情况下，它总是与程序相同的目录。
        
    - Mode
      
        The second argument for open is the mode - indicating whether the file is being opened for reading or writing or… If we don't specify the mode, Python assumes that the file is text, and we want to open the file for reading.
        
        | Character | Meaning |
        | --- | --- |
        | `'r'` | open for reading (default) |
        | `'w'` | open for writing, truncating the file first |
        | `'a'` | open for writing, appending to the end of file if it exists |
        | `'x'` | open for exclusive creation, failing if the file already exists |
        | `'b'` | binary mode |
        | `'t'` | text mode (default) |
        | `'+'` | open for updating (reading and writing) |
    
- Other functions

```python

# Write to the file
f.write('some text')

# Close the file after we are done
f.close()

# read returns all the data in the file
data = f.read()
```

- Attention that we should use ‘a’ mode to write if content already exists in file otherwise it will erase the content inside then write new content.

- With blocks

`with` blocks always ensure the resource is closed, even if an exception occurs inside it. As soon as the control exits the block, the resource will be closed.

```python
# Open a file for writing
with open('myfile', 'w') as f:
    f.write('some text')

# f is automatically closed when control exits the with block

# Open the file again for reading
with open('myfile', 'r') as f:
	# read returns all the data in the file
	data = f.read()

print(data)
```

- Reading from text files
    - The `read()` method of a file object will return a `string`(in the case of text file) or a sequence of `bytes`(in the case of a binary file) that contains the entire contents of the file.
    - If the file being accessed is a text file, the `readline()` method allows the program to access content up to (and including) the next newline ('\n') character. (read one line by one line,)
        - It also works with triple using quote mark method to change line.
    
    ```python
    # Set up a file for reading
    with open('myfile', 'w') as file:
        file.write('Line 1: Some text\n') # Note: you have to include the newline character when writing to the file
        file.write('Line 2: Some more text')
        
    # Demonstrate the readline() method
    with open('myfile', 'r') as file:
        line_one = file.readline()
        line_two = file.readline()
        
    print(line_two) # Just print the second line of the file
    print(line_one.endswith('\n')) # The last character of line_one is the newline character
    print(line_two.endswith('\n')) # line_two does not end in a newline character
    # Line 2: Some more text
    # True
    # False
    ```
    
    Tip:`endswith()`  function: 
    
    If it match return True, else False.
    
    ```
    str.endswith(str[, start[, end]])
    ```
    
     
    
    - Note that The `read()` and `readline()` methods are cumulative - until the file is closed the read methods will skip over any content that has been already read using an earlier call to either `read()` or `readline()` . So if `read()` accesses the entire file, any subsequent `read()` or `readline()` call will simply return the empty string.
    
    ```python
    # Set up a file for reading
    with open('myfile', 'w') as file:
        file.write('Line 1: Some text\n') 
        file.write('Line 2: Some more text')
    
    # Demonstrate using readline() and read() after a previous read() call
    with open('myfile', 'r') as file:
        content = file.read() # this reads the entire contents of the file, so
        next_line = file.readline() # this call to readline() will not return any content
        more_content = file.read() # and this call to read() will not return any content
        
    print(next_line == "")
    print(more_content == "")
    ```
    
    # 二. 数据结构
    
    > A **data structure** is the means by which a program stores pieces of information (i.e., *data*) in a systematic way (i.e., *structured*) so that it can be handled and processed during the program's execution.
    > 
    
    | 格式 | 可修改 | 可索引 | 顺序 | 可重复 |
    | --- | --- | --- | --- | --- |
    | list | 是 | 是 | 有 可更改 | 是 |
    | tuple | 否 | 是 | 有 不可更改 | 是 |
    | set | 是 | 否 | 无 全随机 | 否 |
    | dictionary | 是 | 是（通过Key） | 有（v.3.7之后） | KEY否，Value是 |

## 1. lists（列表）

### Lists basic

A list is an ordered container of objects, possibly empty. The objects can be of any type, and they need **not** all be of the same type. Each is called an *item* of the list.

**List literals**

You can specify a list using a list literal, which is a sequence of expressions, each of which refers to an object, separated by commas, and surrounded by square brackets. For example:

- `[2, 4, 6, 8]`
- `['cat', 'mouse', 'cat', 'mouse']`
- `[1, 3.14, 'a', True]`
- `[]` (the empty list)

**Note that the same object can be included more than once in a list.**

### list functions

**Getting the length:** `len()` function

**Accessing items:** indexing operator `[]` 

**Checking for an item:** using the `in` keyword

**Changing items:  x[0] = 'z’**

**Reversing items:** `reverse()`

**Adding items:** `append()` , `insert()` , `extend()`, `+` operator 

**Removing items:** `pop()` , `del` , `remove()`, `clear()` 

**Others:** `count()` , `index()` , `sum()` , `all()` , `any()` ,

join() 

**For functional programming python3 also has** `map()`, `reduce()`, **and**  `filter()` **functions**.

**Getting the length:** 

Use  `len()` function to find the number of items in a list: 

```python
print(len([1, 2, 3])) # 3 items
print(len(['12', '45'])) # 2 items
print(len([1, 3.14, 'hello', True])) # 4 items
print(len([])) # 0 items
```

**Accessing items:** 

1. Each item in a list has a unique index, **starting from 0**. So, the first item has index 0, the second item has index 1, and so on. You can refer to the items in a list by using the indexing operator `[]`
2. Indexes call also be negative. The last item has index -1, the second last item has index -2, and so on.
3. You can also use the indexing operator to get a *slice* of a list. The syntax for slicing is `list[begin:end]`, where `begin` is the start index and `end` is the end index. The `end`
 index is non-inclusive. (`x[0:3]` returns items with index 0 to 2)
4. You can also use negative indices when slicing
    1. If you don't specify a start index then it is assumed to be zero. If you don't specify an end index then it is assu\med to be the length of the list. If you don't specify either then the whole list is returned.
5. Python allows you to add a third parameter to the slice to control the *step*. The syntax for slicing with a step is `list[begin:end:step]`, where `step` is an integer.

```python
# 1
x = ['a', 'b', 'c', 'd', 'e']
print(x[0])# a
print(x[3])# d
# 2
x = ['a', 'b', 'c', 'd', 'e']
print(x[-1])# e
print(x[-2])# d
# 3
x = ['a', 'b', 'c', 'd', 'e']
print(x[0:3])# ['a', 'b', 'c']
# 4
x = ['a', 'b', 'c', 'd', 'e']
print(x[1:-1])# ['b', 'c', 'd']
# 5
x = ['a', 'b', 'c', 'd', 'e']
print(x[:3])# ['a', 'b', 'c'] 与range一样，不包含最后一个索引值
print(x[1:])# ['b', 'c', 'd', 'e']
print(x[:])# ['a', 'b', 'c', 'd', 'e']  # 切片整个列表时，结束值可以大于列表长度
# 6
x = ['a', 'b', 'c', 'd', 'e']
print(x[::2]) # Every second element
print(x[::3]) # Every third element
print(x[::-1]) # Every element in reverse
print(x[::-2]) # Every second element in reverse
# result for 6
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

**Checking for an item:**

```python
x = ['a', 'b', 'c', 'd', 'e']
if 'c' in x:
    print("'c' is in the list")# 'c' is in the list
else:
    print("'c' is not in the list")
```

**Changing items:**

You can change the value of an item by referring to it using the indexing operator and then assigning it a value: 

```python
x = ['a', 'b', 'c', 'd', 'e']
x[0] = 'z'
print(x)# ['z', 'b', 'c', 'd', 'e']
```

**Reversing items:**

You can reverse the order of items in a list by using the `reverse()`method:

```python
x = ['dog', 'cat', 'mouse', 'horse', 'goat']
x.reverse()
print(x)# ['goat', 'horse', 'mouse', 'cat', 'dog']
```

**Adding items:**

- You can add an item to the end of a list by using the `append()` method:
  
    此函数可以完美地在一个列表中插入一个列表
    

```python
x = ['a', 'b', 'c', 'd', 'e']
x.append('f')
print(x)# ['a', 'b', 'c', 'd', 'e', 'f']
```

- You can insert an item at a specified index by using the `insert()` method:
  
    此函数有一个应用，可以在list中插入list
    

```python
x = ['a', 'b', 'c', 'd', 'e']
x.insert(2, 'x')
print(x)# ['a', 'b', 'x', 'c', 'd', 'e']
```

- You can extend a list with the items from another list by using the `extend()` method:
  
    与append的不同之处是：extend要求的变量是list。
    

```python
x = ['a', 'b', 'c', 'd', 'e']
y = ['x', 'y', 'z']
x.extend(y)
print(x)# ['a', 'b', 'c', 'd', 'e', 'x', 'y', 'z']
```

- You can join two lists by using the `+` operator:

```python
x = ['a', 'b', 'c', 'd', 'e']
y = ['f', 'g', 'h']
print(x + y)# ['a', 'b', 'c', 'd', 'e', 'f', 'g', 'h']
```

**Removing items:**

- You can remove an item by index by using the  `()` method
- if `pop()` isn't given an index then the last index will be removed, the removed element will be returned

```python
x = ['a', 'b', 'c', 'd', 'e']
print(x.pop(2))
print(x)
print(x.pop())
print(x)
# result 
c
['a', 'b', 'd', 'e']
e
['a', 'b', 'd']
```

- You can remove any item by its index with the `del` keyword:

```python
x = ['a', 'b', 'c', 'd', 'e']
del x[1]
print(x)# ['a', 'c', 'd', 'e']
```

- You can remove the first item with a given value by using the `remove()` method:
  
    remove实例会先遍历列表找到元素，再执行去除
    

```python
x = ['a', 'b', 'c', 'd', 'e', 'c']
x.remove('c')
print(x)# ['a', 'b', 'd', 'e', 'c']
```

- You can remove all items from a list by using the `clear()` method:

```python
x = ['a', 'b', 'c', 'd', 'e']
x.clear()
print(x)# []
```

**others:**

- You can use the `count()` method to find the number of times a specified value appears in a list:

```python
x = [1, 3, 7, 8, 7, 5, 4, 6, 8, 5]
print(x.count(7))# 2
```

- You can use the `index()` method to find the index of the first occurrence of a value. If the value is not found then Python raises an ValueError.

```python
x = [1, 3, 7, 8, 7, 5, 4, 6, 8, 5]
print(x.index(7))# 2
```

- `sum()` computes the sum of a list:
  
    接受浮点值。如果list包含字符串会报错。
    

```python
print(sum([1, 3, 7, 8, 7, 5, 4, 6, 8, 5]))# 54
```

- `all()` returns `True` if `all` items evaluate to `True` using the `bool()` function.

```python
print(all([True, True, True]))# T
print(all(['a', 'a', 'a']))# T
print(all(['', 'a', 'b']))# F
print(all([' ', 'a', 'b']))# T 注意空字符串布林值为False，只要有内容即为True，即使是空格。例子在布林章节
```

[](data:image/svg+xml;base64,PD94bWwgdmVyc2lvbj0iMS4wIiBlbmNvZGluZz0idXRmLTgiPz4NCjwhLS0gR2VuZXJhdG9yOiBBZG9iZSBJbGx1c3RyYXRvciAxNi4wLjQsIFNWRyBFeHBvcnQgUGx1Zy1JbiAuIFNWRyBWZXJzaW9uOiA2LjAwIEJ1aWxkIDApICAtLT4NCjwhRE9DVFlQRSBzdmcgUFVCTElDICItLy9XM0MvL0RURCBTVkcgMS4xLy9FTiIgImh0dHA6Ly93d3cudzMub3JnL0dyYXBoaWNzL1NWRy8xLjEvRFREL3N2ZzExLmR0ZCI+DQo8c3ZnIHZlcnNpb249IjEuMSIgaWQ9IkxheWVyXzEiIHhtbG5zPSJodHRwOi8vd3d3LnczLm9yZy8yMDAwL3N2ZyIgeG1sbnM6eGxpbms9Imh0dHA6Ly93d3cudzMub3JnLzE5OTkveGxpbmsiIHg9IjBweCIgeT0iMHB4Ig0KCSB3aWR0aD0iMTJweCIgaGVpZ2h0PSIxMnB4IiB2aWV3Qm94PSIwIDAgMTIgMTIiIGVuYWJsZS1iYWNrZ3JvdW5kPSJuZXcgMCAwIDEyIDEyIiB4bWw6c3BhY2U9InByZXNlcnZlIj4NCjxsaW5lIGZpbGw9Im5vbmUiIHN0cm9rZT0iIzAwMDAwMCIgc3Ryb2tlLW1pdGVybGltaXQ9IjEwIiB4MT0iOS4yMDMiIHkxPSIyLjc5NyIgeDI9IjIuNzk3IiB5Mj0iOS4yMDMiLz4NCjxsaW5lIGZpbGw9Im5vbmUiIHN0cm9rZT0iIzAwMDAwMCIgc3Ryb2tlLW1pdGVybGltaXQ9IjEwIiB4MT0iOS42MjUiIHkxPSI2LjM3NSIgeDI9IjYuMzc1IiB5Mj0iOS42MjUiLz4NCjwvc3ZnPg0K)

- `any()` returns `True` if `any` items evaluate to `True` using the `bool()` function.

```python
print(any([False, True, True]))# T
print(any(['a', 'a', 'a']))# T
print(any(['', 'a', 'b']))# T
print(any([False]))# F
```

[](data:image/svg+xml;base64,PD94bWwgdmVyc2lvbj0iMS4wIiBlbmNvZGluZz0idXRmLTgiPz4NCjwhLS0gR2VuZXJhdG9yOiBBZG9iZSBJbGx1c3RyYXRvciAxNi4wLjQsIFNWRyBFeHBvcnQgUGx1Zy1JbiAuIFNWRyBWZXJzaW9uOiA2LjAwIEJ1aWxkIDApICAtLT4NCjwhRE9DVFlQRSBzdmcgUFVCTElDICItLy9XM0MvL0RURCBTVkcgMS4xLy9FTiIgImh0dHA6Ly93d3cudzMub3JnL0dyYXBoaWNzL1NWRy8xLjEvRFREL3N2ZzExLmR0ZCI+DQo8c3ZnIHZlcnNpb249IjEuMSIgaWQ9IkxheWVyXzEiIHhtbG5zPSJodHRwOi8vd3d3LnczLm9yZy8yMDAwL3N2ZyIgeG1sbnM6eGxpbms9Imh0dHA6Ly93d3cudzMub3JnLzE5OTkveGxpbmsiIHg9IjBweCIgeT0iMHB4Ig0KCSB3aWR0aD0iMTJweCIgaGVpZ2h0PSIxMnB4IiB2aWV3Qm94PSIwIDAgMTIgMTIiIGVuYWJsZS1iYWNrZ3JvdW5kPSJuZXcgMCAwIDEyIDEyIiB4bWw6c3BhY2U9InByZXNlcnZlIj4NCjxsaW5lIGZpbGw9Im5vbmUiIHN0cm9rZT0iIzAwMDAwMCIgc3Ryb2tlLW1pdGVybGltaXQ9IjEwIiB4MT0iOS4yMDMiIHkxPSIyLjc5NyIgeDI9IjIuNzk3IiB5Mj0iOS4yMDMiLz4NCjxsaW5lIGZpbGw9Im5vbmUiIHN0cm9rZT0iIzAwMDAwMCIgc3Ryb2tlLW1pdGVybGltaXQ9IjEwIiB4MT0iOS42MjUiIHkxPSI2LjM3NSIgeDI9IjYuMzc1IiB5Mj0iOS42MjUiLz4NCjwvc3ZnPg0K)

- join( ) statement **(重要列表操作)**
    - If join() is applied to the empty string, then all those characters are “glued” together
        - 常用于将列表转换成字符串，列表内容需为数字否则会报错。
    
    ```python
    list_duplicate = [1,1,0,0,1,1,0,0,0,0,1,1]
    a = ''.join(list_duplicate) # join接受一个序列或者一个生成器
    
    [str(symbol) for symbol in tape] # ['0', '0', '1', '1', '1', '0']
    ''.join([str(symbol) for symbol in tape]) # '001110'
    '+A+'.join([str(symbol) for symbol in tape]) # '0+A+0+A+1+A+1+A+1+A+0'
    '|'.join([str(symbol) for symbol in tape]) # '0|0|1|1|1|0'
    ```
    
- split( ) statement
  
    通过目标分隔符将字符串变成列表。
    

```jsx
print('09.05.1998'.split('.')) # ['09', '05', '1998']

y = 'The cat sat on the mat'
print(y.split(' '))#['The', 'cat', 'sat', 'on', 'the', 'mat']
z = '12:30:45'
print(z.split(':'))#['12', '30', '45']

# 如果分隔符前没有元素，会出现一个空值
'aXaaXaaaXaaaXaaXaX'.split('a')
['', 'X', '', 'X', '', '', 'X', '', '', 'X', '', 'X', 'X'] # 注意第一个元素
```

使用技巧：如果括号里什么都不填，默认分隔符还是空格，而且不管几个空格都会自动分割。

```python
words = 'we are  the      champine'
word = words.spilt()
print(word) # ['we', 'are', 'the', 'champine']
```

**Sorting lists**

Basic sorting

- You can sort the elements of a list by using the `sort()` method, which orders the items by comparing their values using the `<` operator.

```python
x = [1, 5, 4, 2, 3]
x.sort()
print(x)# [1, 2, 3, 4, 5]

x = ['c', 'a', 'e', 'b', 'd']
x.sort()
print(x)# ['a', 'b', 'c', 'd', 'e']
# 如果存在大写字母，则它排在小写字母之前，因为在ascii码表中，大写字母排位在前
```

- You can sort the elements in reverse order by passing the keyword argument `reverse=True:`

```python
x = [1, 5, 4, 2, 3]
x.sort(reverse=True)
print(x)# [5, 4, 3, 2, 1]
```

- You can also sort the list by using the function `sorted`:
  
    与x.sort()函数的区别是，sorted仅将结果存入变量中而不会改变原始list，上面的sort()会直接改变原list。
    

```python
x = [1, 5, 4, 2, 3]

y = sorted(x)
print(y)# [1, 2, 3, 4, 5]
print(x)# [1, 5, 4, 2, 3]

y = sorted(x, reverse=True)
print(y)# [5, 4, 3, 2, 1]
```

Sorting with a function

- Suppose you have a list of words and you want to sort them by length. If you use the sort() method then you will get the wrong result - it will sort them alphabetically.
- What you need to do is sort using a function that returns, for each item in the list, a value that you would like to sort the item by. In this case we want to sort by length, so we can use the len() function.

```python
x = ['dog', 'chicken', 'mouse', 'horse', 'goat', 'donkey']
x.sort(key=len)
print(x)# ['dog', 'goat', 'mouse', 'horse', 'donkey', 'chicken']

# 长度相同的item，不改变其原有顺序
```

**Looping through lists**

- It is very common to loop through the items in a list one by one. You could access each element using its index - and use a `while` statement to go through the whole list. But it is better to use a `for` loop, which is custom-made for this kind of thing.
- `break` and `continue` can also be used inside `for` loops.

```python
vowels = ['a', 'e', 'i', 'o', 'u']
i = 0
while i < len(vowels):
    print(vowels[i])# a e i o u
    i += 1

vowels = ['a', 'e', 'i', 'o', 'u']
for v in vowels:
    print(v)# a e i o u

vowels = ['a', 'e', 'i', 'o', 'u']
# -----------------------------------------
print('Everything before o:')
for v in vowels:
    if v == 'o':
        break
    print(v)

print('Everything except o:')
for v in vowels:
    if v == 'o':
        continue
    print(v)
```

**Enumerating**

Sometimes when we loop through a list we need to use the **index** of an item and its **value** both. We can do this by using the `enumerate()` function.  （这个函数把每个变量和其索引联系起来）

```python
vowels = ['a', 'e', 'i', 'o', 'u']
for i, v in enumerate(vowels): # i index\ v variable
	print('The vowel at index', i, 'is', v)

#The vowel at index 0 is a
#The vowel at index 1 is e
#The vowel at index 2 is i
#The vowel at index 3 is o
#The vowel at index 4 is u
```

### range (important)

- 它会产生一个列表，从给定的第一个数开始，到给定的最后一个数之前结束，也就是说并不包括给定的最后一个数。
- 可以自定义开始和结束的数值，以及步长，参考代码说明。

```python
range(1,100,2):
range(start,stop,[step]): # defult step = 1
# 例如
print(list(range(0,10,1)))# [0,1,2,3,4,5,6,7,8,9]
```

### **List of lists**

列表的组成元素也是列表

- 可单独取出每个列表元素的值（例2）

```python
numbers = [[1,2,3],[3,4,5],[6,7,8]]
print(len(numbers)) #3
print(numbers[0]) #[1,2,3]

numbers.reverse()
print(numbers)#[[6, 7, 8], [3, 4, 5], [1, 2, 3]]
#------------------------------------------------
#例2
numbers = [[1,2,3],[3,4,5],[5,6,7]]
print(len(numbers[0])) #3
print(numbers[0][0]) #1

numbers[0].reverse()
print(numbers[0]) #[3, 2, 1]
```

### **Strings as lists**

- In Python we can think of a string as being a list of characters. We can access characters using indices, and we can get slices of strings.

```python
x = 'abcd'
print(x[1]) #b
```

- the result of the `[]` indexing operator always returns a string. Even on strings with a single element.

```python
x = 'a'
print(x[0]) #a
print(x[0] == x) #True
print(type(x[0])) #<class 'str'>
```

- The other major difference between strings and lists is that the values on a particular index cannot be reassigned.

```python
# Strings CANNOT be reassigned using the index
x = 'abcd'
x[1] = 'X'
print(x)
#TypeError: 'str' object does not support item assignment
```

- **Slicing strings**
  
    The syntax we've seen for slicing lists will also work for strings
    
    ```python
    y = 'abcdef'
    print(y[1:3])
    print(y[1:-2])
    #bc
    #bcd
    ```
    

### **Files as lists**

- **`readlines()` 函数读取**

第一周关于读写文件的函数中，使用 `readline()` 单行读取， read()读取全部内容。`readlines()`

是两者的折中：读取全部内容但逐行返回结果成为列表：

```python
# Set up the file for reading
with open('myfile', 'w') as file:
    file.write('Line 1: Some content\n')
    file.write('Line 2: ...\n')
    file.write('Line 3: Last line')
    
with open('myfile', 'r') as file:
    content = file.readlines()
    
print(content) # Note that the newline characters are included in the lines that had them
# ['Line 1: Some content\n', 'Line 2: ...\n', 'Line 3: Last line']
```

- **`writelines()` 函数写入**

此函数可以一次写入多行内容。但注意给定的内容需为列表格式的字符串，且每行都应以换行符（\n)结尾，否则所有内容会写在同一行。

```python
lines = ['Line 1: The cat\n', 'Line 2: sat on\n', 'Line 3:', ' the mat']

with open('myfile', 'w') as file:
    file.writelines(lines)

# Open the file to see the result
with open('myfile', 'r') as file:
    content = file.readlines()
    for line in content:
        print(line) #若想消灭下结果中的空行，改为print(line,end=''),end=函数在W1基础函数有介绍
#Line 1: The cat
#
#Line 2: sat on
#
#Line 3: the mat
```

- 把文件作为列表处理

Because processing files one line at a time is a very common task, Python allows you to use the `for` command to iterate through the lines of a file as if a file object were a list of lines. 

```python
# Set up the file for reading
with open('myfile', 'w') as file:
    line_one = 'Line 1: Some content\n'
    line_two = 'Line 2: ...\n'
    line_three = 'Line 3: Last line'
    file.writelines([line_one, line_two, line_three])
    
# Demonstrate using the for command to loop through the lines of a file
with open('myfile', 'r') as file:
    for line in file:
        print(line)
        print(line.endswith('\n'))
```

## 2. **Tuples（元组）**

> 不可修改的列表，数据库基本概念
> 

**Tuple literals**

A tuple is a list that is *immutable*, which means that it cannot be modified.

Tuple literals are like list literals, except you use round brackets rather than square brackets:

注意可以省去圆括号，数据依然会被识别为元组（见第五行）

```python
(2, 4, 6, 8)

('cat', 'mouse', 'dog')

(1, 3.14, 'a', True)

()  #(the empty tuple)

0,2,3,5  #如果将此行输出结果是：（0，2，3，5），依然是元组
```

list的部分函数也适用于Tuple：

- `len()` 确定长度、
- `in` 检查元素是否存在， `count` 元素数量计数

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
z = x + y # Note this will give a tuple
print(z) # (1, 2, 3, 4, 5, 6)
```

以及：

- Use `for` to loop through the items
- Use `sum`, `all`, and `any` to combine items of the appropriate type.

- 但由于其不变性，一切修改指令都会报错，如赋值语句、append()、remove()、T.sort()。

**属性和用法**

- 元组可以被视为多维字面常量，其包含的各数值联系紧密。数值顺序很重要不可以更改，改变后的元组和原来的不同，如`('John', 'Smith')` and `('Smith', 'John')` are fundamentally different objects.
- So, it is more sensible to view a tuple as a single, complex, object, rather than as a collection of smaller objects. This makes tuples ideal for representing data where there is a strong connection between the components and where it should be difficult for a programmer to alter one aspect independently of the others.

## 3. **Sets（集合）**

> set是一组无序无重复的数据，就像数学中集合的概念。set数据结构最大的作用就是去除重复的元素。
> 

**Set literals**

Set literals are like list literals, except you use curly brackets rather than square brackets:

- {2, 4, 6, 8}
- {'cat', 'mouse', dog'}
- {1, 3.14, 'a', True}
- set() 空集合
    - {} 空括号默认是字典，所以创建空集合时必须用set（）

**Unordered and unique**

- 由于它的无序性，集合不能像列表一样被索引

```python
x = {'cat', 'mouse', 'dog'}
print(x[0]) # Error
```

- 同样由于它的无序性，无法确定python排列元素的顺序

```python
vowels = {'a', 'e', 'i', 'o', 'u'}
print(vowels)
# {'e', 'i', 'a', 'o', 'u'}
```

- 由于不会重复，包含多个重复元素时只有第一个保留其余忽略

```python
x = {'cat', 'mouse', 'dog', 'cat', 'cat'}
print(x)# {'mouse', 'cat', 'dog'}
```

**通过函数处理**

- 同样
- 可以通过`len()` 确定长度、`in` 检查元素是否存在
- 也可以通过For循环，但如上所述，不确定循环的顺序

```python
for vowel in {'a', 'e', 'i', 'o', 'u'}:
    print(vowel.upper()) # UOAEI
```

- 增加与删除
    - Adding items
    
    ```python
    vowels = set()
    vowels.add('a')
    vowels.add('e')
    vowels.add('e') # No error, just not added
    print(vowels)# {'a', 'e'}
    ```
    
    - Adding multiple items
    
    ```python
    vowels = set()
    vowels.update('a', 'e')
    print(vowels)# {'e', 'a'}
    ```
    
    - Removing items
      
        You can remove items from a set using the set's `remove()` or `discard()` methods. If the item is not in the set then using `remove()` will cause an error, but using `discard()` will not:
        
    
    ```python
    vowels = {'a', 'e', 'i', 'o', 'u'}
    vowels.remove('a')
    print(vowels)
    vowels.discard('f') # No error
    print(vowels)
    vowels.remove('f') # 会在此行报Error 
    ```
    
    - You can remove all items from a set by using the set's `clear()` method:
    
    ```python
    vowels = {'a', 'e', 'i', 'o', 'u'}
    vowels.clear()
    print(vowels)# set()
    ```
    
    - 上述remove方式，在元素不存在时会报错，而使用`discard()`则不会
    
    ```python
    vowels.discard('a')
    ```
    

**多集合操作**

- **Union of two sets （并集）**

![Untitled](Principles%20of%20Programming(Python)/Untitled.png)

You can get the union of two sets using either the `|` operator or the `union()` method:

```python
evens = {2, 4, 6, 8}
primes = {2, 3, 5, 7}
print(evens | primes)
print(evens.union(primes))
print(primes.union(evens))
# {2, 3, 4, 5, 6, 7, 8} 2重复仅保留一个
```

- **Intersection of two sets（交集）**

![Untitled](Principles%20of%20Programming(Python)/Untitled%201.png)

You can get the intersection of two sets using either the `&` operator or the `intersection()` method:

```python
evens = {2, 4, 6, 8}
primes = {2, 3, 5, 7}
print(evens & primes)
print(evens.intersection(primes))
print(primes.intersection(evens))
# {2}
```

- **Difference between two sets**

![Untitled](Principles%20of%20Programming(Python)/Untitled%202.png)

You can get the difference between two sets using either the `-` operator or the `difference()` method:

```python
evens = {2, 4, 6, 8}
primes = {2, 3, 5, 7}
print(evens - primes)
print(evens.difference(primes))
print(primes - evens)
print(primes.difference(evens))
#{8, 4, 6}
#{8, 4, 6}
#{3, 5, 7}
#{3, 5, 7}
```

**相比于列表的优点**

- 独有集合操作指令union\intersection
- 保证存有的元素独一无二且无序
- 由于python储存方式的不同，可能存在运行效率提升
- 表明其属性的重要性

## 4. **Dictionaries（字典）**

dict是另一种可变容器模型，且可存储任意类型对象。

- 字典的每个键值 (`key=>value`) 对用冒号 (**:**) 分割，每个对之间用逗号 (**,**) 分割，整个字典包括在花括号 (**`{}`)** 中

```python
scores = {
	'Alice': 0,
	'Bob': 1,
	'Eve': 2,
	'Mallory': 3,
}
print(scores)# {'Alice': 0, 'Bob': 1, 'Eve': 2, 'Mallory': 3}
```

- 在python3.7之后的版本中字典是有序的，之前版本是无序的
- 键和数值可以是任意类型，键值和数值各自也不需要是同一种类型。不过好的编程习惯是保持类型一致。
    - 列表的键必须是不可变类型如单个数值变量、元组，如不可以是列表

```python
dictionary = {
    1: 'one',
    'two': 2, # Mixing key types is not good practice as it can lead to confusion
    3: 3
}

print(dictionary)
# {1: 'one', 'two': 2, 3: 3}
```

- **键必须是唯一不重复的**，但值则不必。（many-one relationship）
  
    如果存在重复的键值，只有最后一个会被保存
    

```jsx
scores = {
    'Alice': 1,
    'Bob': 1
}

print(scores)

scores = {
    'Alice': 0,
    'Alice': 1
}

print(scores)
```

- **索引**

通过键值检索对应数值，键值不必须为整数型数字（可以是字符）。

```python
scores = {
	'Alice': 0,
	'Bob': 1,
	'Eve': 2,
	'Mallory': 3,
}
print(scores['Alice'])# 0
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

- **更快更方便创建字典的方法**
  
    构造函数 dict() 可以直接从键值对序列中构建字典
    

```python
>>> dict([('Runoob', 1), ('Google', 2), ('Taobao', 3)])
{'Runoob': 1, 'Google': 2, 'Taobao': 3}

>>> {x: x**2 for x in (2, 4, 6)}
{2: 4, 4: 16, 6: 36}

>>> dict(Runoob=1, Google=2, Taobao=3)
{'Runoob': 1, 'Google': 2, 'Taobao': 3}
```

- **删除**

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

- **迭代**
    - 与列表相同的方式： (只能打印键值）
    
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
    
    - 也可以循环打印数值通过value()函数
    
    ```python
    for x in thisdict.values():
      print(x)
    ```
    
    - 针对于字典的方式： (打印键值和数值）
    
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
    
- **get()函数获取值**
  
    语法：
    
    ```
    dict.get(key[, value])
    ```
    
    - key -- 字典中要查找的键。
    - value -- 可选，如果指定键的值不存在时，返回该默认值。
    - 返回键对应的值，键不存在不会报错，返回默认值none或者设置的默认值
    
    ```python
    tinydict = {'Name': 'Runoob', 'Age': 27}
    print ("Age : %s" %  tinydict.get('Age')) # 27
    print ("Sex : %s" %  tinydict.get('Sex')) # 没有设置 Sex，也没有设置默认的值，输出 None 
    print ('Salary: %s' % tinydict.get('Salary', 0.0))# 没有设置 Salary，输出默认的值  0.0
    ```
    
    - get() 方法 Vs dict[key] 访问元素区别
        - **get(key)** 方法在 key（键）不在字典中时，可以返回默认值 **None** 或者设置的默认值。
        - **dict[key]** 在 key（键）不在字典中时，会触发 **KeyError** 异常。
    - 对于嵌套字典的使用方法：
      
        ```python
        tinydict = {'RUNOOB' : {'url' : 'www.runoob.com'}}
        
        res = tinydict.get('RUNOOB', {}).get('url')
        print("RUNOOB url 为 :  %s" % str(res)) # RUNOOB url 为 :  www.runoob.com
        ```
        

**字典属性**

- 列表、元组、集合代表一组数据，字典代表键和数据之间的映射关系，常用于需要不断调整索引值来对应两个列表的情况
- 多键可以同值，但是单键最多连接一个值。若需要单键对应多值，可以在 键-值对 中使用列表作为值
- 以索引值为键值的情况下，列表也可视为字典。但是在增删元素时其索引值并不恒定，而字典的数值变动不影响键值。两种方式各有优缺点

## 5. **Converting between lists, tuples, sets and dictionaries**

- 使用the `list()`, `tuple()`, `set()` 函数在前三种数据类型之间切换：

```python
x = [1, 1, 1, 2, 3, 4, 5]
print(tuple(x))
print(set(x))

x = { 1, 2, 3 }
print(list(x))
print(tuple(x))

x = (1, 2, 3)
print(list(x))
print(set(x))
#(1, 1, 1, 2, 3, 4, 5)
#{1, 2, 3, 4, 5}
#[1, 2, 3]
#(1, 2, 3)
#[1, 2, 3]
#{1, 2, 3}
```

- 将字典以列表形式打印时，仅会返回键值。若想同时返回键-值，使用items()函数：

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

- dict()函数可以将列表形式的键-值对转换为字典：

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

## 6. **List comprehension（**列表推导式）

> 列表推导式（list comprehension）提供了一种优雅的生成列表的方法，能用一行代码代替十几行代码，而且不损失任何可读性。**而且，性能还快很多很多。**列表解析是Python迭代机制的一种应用。是一个将一个列表（实际上是任意可迭代对象）转换成另一个列表的工具。在转换时，每个元素都可以按照某个条件被包含在新的列表中，并根据需要做出一些变换。
> 
- 普通的生成列表方式：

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

- 使用列表推导式的方式：
    - 语法：new_list = [*expression_for_member* for *member* in *iterable/* if *condition*]
        - 1.*expresion_for_member*是表达式
        - 2. *member*是可迭代的对象或值
        - 3. *iterable*是一 list, set, 序列生成器或可以一次返回其元素的任何其他对象
        - 4. if 是过滤条件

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

```python
a=[1,2,3,4]
b=[4,5,6,7]
[i*j for i,j in zip(a,b)]
```

> 补充：zip()函数将对象中对位元素打包成元组。如果元素数量不一致，则返回列表长度与最短对象相同。python3.0版本*zip() 返回的是一个对象。如需展示列表，需手动 list() 转换*
> 

# 三. 代码模块化

> 程序模块化可以将复杂的程序分解成小块，使其更易于理解、方面维护代码（包括易于隔离、修改问题代码）。同时，利于代码重复使用（减少犯错机会、强调项目各部分的联系和整体设计、以及令更新代码更简单（只改一处））。
> 

> Python提供多种促进程序模块化的结构：function, objects, libraries.
> 

## 1.**Creating functions**

- **def 函数**

```python
def say_hello():
    print('Hello')
say_hello() # Hello
```

在A函数内嵌入B函数，呼叫A的时候B可以被运行，但是不能在一个函数内定义另一个函数

- **add parameters**

```python

def say_hello(name):
	print('Hello,', name)
    
say_hello('James')#Hello, James
```

运行时输入的变量数要和定义的相同，否则报错

- **Adding default values**

```python
def say_hello(name = 'James'):
	print('Hello,', name)
say_hello() # The default value will be used
say_hello('Sarah') # The default value will not be used
#output
	#Hello, James
	#Hello, Sarah
--------------------------------
def say_hello(name = None):
    if name is None:
        print('No name was provided')
    else:
        print('Hello,', name)
say_hello()
say_hello('Sarah')
#output
	#No name was provided
	#Hello, Sarah
```

无输入则默认输入是缺省值，防止报错。可以将默认值定义为none来标明是否有值输入。

注意尽可能不要将可变类型（如列表，字典）作为函数的默认参数，调用函数时会改变默认值。正确的方式是默认参数定义为None，在函数中判断如果不给参数就将none替换为想要要定义的值。

- **Returning values**

```python
def sum(x, y):
    return x + y

print(sum(1, 2))#3
------------------------------
def sum(x, y):
    return x + y
    print('Test') # Will not be executed
    
print(sum(1, 2))#3
```

注意return指令会终止函数块的运行，所以return之后的代码不会被执行

利用这个特性，可以在函数内将return 放入if 内来形成两种路径

```python
def ends(string):
    first_char = string[0]
    last_char = string[-1]
    return first_char, last_char
print(ends('Australia'))#('A', 'a')
print(ends('Australia')[0])#A
print(ends('Australia')[1])#a
```

用逗号分隔可以返回多个值

- 多变量输入以及区分

```python
def divide(numerator, denominator, num_places):
	return round(numerator/denominator, num_places)

# Not clear which number is which, and order matters:
print(divide(5, 6, 3))#0.833
print(divide(3, 6, 5)) # Different result ：0.5
--------------------------------------
def divide(numerator, denominator, num_places):
	return round(numerator/denominator, num_places)

# Clear which number is which, and order doesn't matter:
print(divide(numerator = 5, denominator = 6, num_places = 3))#0.833
print(divide(num_places = 3, denominator = 6, numerator = 5)) # Same result：0.833
```

 变量多了容易分不清彼此。直接标明输入的数据给到哪个变量，则输入顺序不再重要。

- 单变量多值输入

```python
def smallest(numbers): # Expects numbers to be a list
    smallest = numbers[0]
    for n in numbers:
        if n < smallest:
            smallest = n
    return smallest
print(smallest([42, 12])) # Provide a single list of 2 numbers
print(smallest([4, 11, 15, 2, 3])) # Provide a single list of 5 numbers
#output
#12
#2
-------------------------------------------------------
def smallest(*numbers):
    smallest = numbers[0]
    for n in numbers:
        if n < smallest:
            smallest = n
    return smallest
print(smallest(42, 12)) # Provide 2 arguments
print(smallest(4, 11, 15, 2, 3)) # Provide 5 arguments
```

普通多值输入需要输入列表，加星号后就不用了，程序自动把输入值组成元组

- pass函数用法与for， while一致

- **Variable scope**

函数内定义变量被称为 ’locally defined’ ，不会传递到函数外：

```python
x = 3 # Globally defined x

def my_func():
    x = 5 # Locally defined x - changes to this x will not be reflected outside the function
    
my_func() # even calling my_func() will not change the global x variable.
print(x) # Calls print on the global x variable.
#output
#3
```

如上所示，即使变量名相同也不会互相影响

如果想使用函数内的变量，可定义为函数的参数并使用return返回这个值

```python
x = 3

def my_func(y):  # y is a locally defined variable
    return y+2   # make the changes to y and pass them back as the return value

x = my_func(x) # This will update the globally defined variable x
print(x) # 5
```

## 2.**Recursion**

> 适用于不断重复，且每轮变量都与上次有关的操作。递归可以简化代码（维护简单），强调简单问题与所需解决问题的联系。
> 

计算阶乘的普通方法：（迭代）

```python
def factorial(n):
	result = 1
	for x in range(1, n+1):
		result *= x
	return result

number = int(input('Enter a number: ')) # Must convert the input to an integer
print('The factorial of', number, 'is', factorial(number))
#Enter a number: 7
#The factorial of 7 is 5040
```

但是由于每轮计算的值都与上次有关，可以是用更简单的递归方式：

```python
def factorial(n):
    if n == 1:   #终止迭代的条件，别忘了！！！
        return 1
    else:
        return n * factorial(n-1) # Recursion - the function calls itself

number = int(input('Enter a number: ')) # Must convert the input to an integer
print('The factorial of', number, 'is', factorial(number))
```

- 递归的表达更简练容易写，不过迭代内存花费大，可能在大规模循环时用尽内存停止
    - 所以写迭代语句注意表达正确，避免因死循环导致上述后果
- 迭代的内存效率更高，一般不会出现次数过多停止的情况
- 但有些情况，递归的操作不能通过迭代写出来

## 3.**Nested functions**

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
print(acronym('world health organisation'))
```

- 被嵌套的函数仅属于包含它的函数，不能在外部被呼叫。比如上例，upper_first(string)无法在acronym(string)外被呼叫，会报错显示未定义。
- 但是外部定义的函数可以在另一个函数的定义内部被呼叫。比如上例，如果upper_first(string)在acronym(string)外部定义，则可以在acronym(string)内部使用定义好的upper_first(string)。

## 4.**Lambda functions**

> Sometimes you might want to define a function without giving it a name. 尤其适合只用一次的函数
> 

例：使用最后一个字母排序列表，常规方式：

```python
def last_letter(name):
    return name[-1]

names = ['Geoff', 'Kim', 'Louise', 'Tam', 'Helen']
names.sort(key=last_letter) # Use the function defined above
print(names) # ['Louise', 'Geoff', 'Kim', 'Tam', 'Helen'] 
#由于kim, tam尾字母相同，所以两者顺序不发生改变
```

另一种方式，在sort()内部定义使用lambda函数：

```python
names = ['Geoff', 'Kim', 'Louise', 'Tam', 'Helen']
names.sort(key=lambda name: name[-1]) # No need to define a function in advance
print(names)# ['Louise', 'Geoff', 'Kim', 'Tam', 'Helen']
```

lambda函数仅在sort内使用一次，省时省力

- 语法：
  
    ```python
    lambda *parameter(s)*: *expression*
    
    可以有多个参数：
    print((lambda a, b: a + b)(7,8))#15
    可以直接赋值给变量
    x = lambda a : a + 10
    ```
    

## 5.**Functions as objects**

Functions are objects, and you can use them as values just like other values such as numbers, strings, lists, and so on.

例：函数作为参数

```python
def add(x, y):
	return x + y
def subtract(x, y):
	return x - y
def apply(f, x, y):
	return f(x, y)

print(apply(add, 10, 1))# 11
print(apply(subtract, 10, 1))# 9
```

例：复合函数

```python
def add1(x):
	return x + 1
def subtract1(x):
	return x - 1
def compose(f, g):
	return lambda x: f(g(x)) #higer order function

add2 = compose(add1, add1)
print(add2(10))# 12
do_nothing = compose(add1, subtract1)
print(do_nothing(10))# 10
```

# 四. 创建类和引入模组

## 1.**Creating classes**

- A class is used to define a collection of objects by specifying the attributes (i.e., fields and methods) that each object of that class should contain.
- You can define your own classes and create instances of those classes.
- for example:
    - **class: String**
    - **instances (object): ‘hello’**

**Defining a class**

- You can define a class using the `class` statement, and a block of code in which you define attributes and methods of the class.
- If you don't want to define any attributes or methods, then you can use `pass`.
  
    ```python
    class Person: # 定义class时，按惯例第一个字母应该大写
        first_name = None # 属于类变量，所有实例共享
        last_name = None
    ```
    

**Creating instances (object)**

- Once you have defined the class you can create instances of it, by using the class's *constructor*.  In the example above it is the function `Person()`.
- Each instance is an object, and you can modify its two attributes:
  
    ```python
    class Person:
        first_name = None
        last_name = None
    
    person = Person() # class's constructor
    print(person.first_name, person.last_name)
    #None None
    
    person.first_name = 'Brad' #使用‘.’来访问属性
    person.last_name = 'Pitt'
    print(person.first_name, person.last_name)
    #Brad Pitt
    ```
    

**Defining a constructor**

- You can define the constructor by creating the special method `__init__` in the class block.
- The first argument must always be named `self` and represents the newly constructed object. Any other arguments to the constructor can be added as normal.
  
    ```python
    class Person:
        def __init__(self, first_name, last_name):
            self.first_name = first_name #self.后面的变量才是真正的属性变量，不是等号右的
            self.last_name = last_name
    
    person = Person('Brad', 'Pitt')
    print(person.first_name, person.last_name) #Brad Pitt
    ```
    

**Defining instance methods**

- We can also define functions in the class block, which can then be called on an object created from the class.
- The functions we define must have `self` as the first parameter and Python will automatically set it to the instance.
  
    ```python
    class Person:
        def __init__(self, first_name, last_name):
            self.first_name = first_name # 实例变量，加self。属于实例自己
            self.last_name = last_name
        def full_name(self):
            return self.first_name + ' ' + self.last_name
        def reverse_name(self):
            return self.last_name + ', ' + self.first_name
    
    person = Person('Brad', 'Pitt')
    print(person.full_name())
    print(person.reverse_name())
    #Brad Pitt
    #Pitt, Brad
    ```
    

**Defining class methods**

- Sometimes you might want to add methods to a class itself, rather than to instances of the class. These are called *class methods*.
- You can make a method a class method by omitting the `self` parameter from the method definition.
  
    ```python
    class MyClass:
        def myClassMethod():
            print('Hi from the class')
            
        def myInstanceMethod(self):
            print('Hi from the instance')
        
    MyClass.myClassMethod()
    MyClass().myInstanceMethod()
    #Hi from the class
    #Hi from the instance
    ```
    
    The method can be invoked by using the class name and the method name. It provides a way of organising methods that are related to the class, but do not belong on the instances themselves.
    

**Adding docstrings**

本质是字符串。一串可以被程序读取的评论

```python
class Person:
    '''Represents a person''' #对class的评论
    def __init__(self, first_name, last_name):
        self.first_name = first_name
        self.last_name = last_name
    def full_name(self):
        '''Returns <first_name> <last_name>'''
        return self.first_name + ' ' + self.last_name
    def reverse_name(self):
        '''Returns <last_name>, <first_name>'''
        return self.last_name + ', ' + self.first_name
```

**Inheritance**

We do not always have to start from scratch when writing a class. If the class we are writing is a *specialized* version of another class we already wrote, we can use *inheritance*.

- When one class *inherits* from another:
    - it uses all the attributes and methods of the first class.
    - The original class is called the *parent* class, and the new class is the *child* class.
    - The child class can inherit all the attributes and methods of its parent class, but it can also define its own attributes and methods.

```python
class Person:
    def __init__(self, first_name, last_name):
        self.first_name = first_name
        self.last_name = last_name
    def full_name(self):
        return self.first_name + ' ' + self.last_name
    def reverse_name(self):
        return self.last_name + ', ' + self.first_name

class Employee(Person): #子类
    role = None
    def full_name(self): #与父类函数同名，会覆盖掉父类函数的功能
        return self.first_name + ' ' + self.last_name + ', ' + str(self.role)

emp = Employee('John', 'Smith')
print(emp.full_name())
emp.role = 'Director'
print(emp.full_name())
print(emp.reverse_name())

e2 = Person('Abc', 'Def')
print(e2.full_name())
#output
#John Smith, None
#John Smith, Director
#Smith, John
#Abc Def
```

## 2.**Special methods**

**`__str__`**

定义打印时的形式

```python
class Person:
    def __init__(self, first_name, last_name):
        self.first_name = first_name
        self.last_name = last_name
    def __str__(self):
	    return self.first_name + ' ' + self.last_name

person = Person('Brad', 'Pitt')
print(person) # Brad Pitt
-------------如果不定义的话：
class Person:
    def __init__(self, first_name, last_name):
        self.first_name = first_name
        self.last_name = last_name

person = Person('Brad', 'Pitt')
print(person) # <__main__.Person object at 0x7f0f8b69cc70>
```

**`__eq__`, `__lt__`, `__le__`, `__ne__`, `__gt__`, `__ge__`**

分别对应=, <, ≤, ≠, >, ≥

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

**`__bool__`**

You can implement this method if your class has a valid conversion to a Boolean.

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

if x:
	print(x) # 无输出，因为if条件不成立
	
if y:
	print(y) # MyClass<20>
```

## 3.**Importing modules**

**基本格式：**

```python
import math
print(math.floor(3.14))# 3
```

上述方式不可以直接使用floor函数，必须是VAR.floor()，除非：

```python
from math import floor
print(floor(3.14))# 3

# 引入多个method
from math import floor, ceil
print(floor(3.14)) # 3
print(ceil(3.14)) # 4 
	# ceil：与round、floor相反--向上取整

# 引入所有method并可以直接使用函数名
from math import *
print(floor(3.14))
print(ceil(3.14))
```

这样就可以直接使用method了

**使用dir()查看模组中所有可用的method**

```python
import math
print(dir(math))
# ['__doc__', '__file__', '__loader__', '__name__', '__package__', '__spec__', 'acos', 'acosh', 'asin', 'asinh', 'atan', 'atan2', 'atanh', 'ceil', 'comb', 'copysign', 'cos', 'cosh', 'degrees', 'dist', 'e', 'erf', 'erfc', 'exp', 'expm1', 'fabs', 'factorial', 'floor', 'fmod', 'frexp', 'fsum', 'gamma', 'gcd', 'hypot', 'inf', 'isclose', 'isfinite', 'isinf', 'isnan', 'isqrt', 'lcm', 'ldexp', 'lgamma', 'log', 'log10', 'log1p', 'log2', 'modf', 'nan', 'nextafter', 'perm', 'pi', 'pow', 'prod', 'radians', 'remainder', 'sin', 'sinh', 'sqrt', 'tan', 'tanh', 'tau', 'trunc', 'ulp']
```

**引入过程中可以给模组重命名**

```python
import numpy as np
```

## 4.**Importing your own code**

> 在一个项目中引入其他xxxx.py文件
> 

**引入和直接运行的区分**

在引入一个文件时，文件中现存的函数会自动被执行！

为了在不同用途下都能很好地使用现有文件，python存在一个变量__name__

- 如果文件被直接运行，此变量被设置为`'__main__'`
- 如果被引入，被设置为引入项目的名称

```python
#被引入文件my_library.py
def hello(): 
    print('This will never be printed unless hello() is called')
    
if __name__ == '__main__': # 判断放在函数内进行，阻止变量成为全局变量
    print('This is printed when the code is directly executed')
else:
    print('This is printed when the code is imported')
    
print('This will always be printed')

# 引入文件my_code.py
import my_library

print('Done')

# 直接运行my_library.py结果
#This is printed when the code is directly executed
#This will always be printed

# 运行my_code.py结果
#This is printed when the code is imported
#This will always be printed
#Done
```

判断__name__的结果，以应用在不同场景

补充：被双下划线包围的变量（__name__)在python中约定为隐藏变量，不应该直接修改

<aside>
💡 注意：如果想重复使用一个项目，则应该使用`if __name__ == '__main__'` 包围执行代码

</aside>

## 5.**Try…except 函数处理异常**

<aside>
💡 `try...except`是python为程序员提供处理异常的一种措施，python会捕获到try中的异常，并且当try中某一行出现异常后，后面的代码将不会再被执行；而是直接调用except中的代码。这样做能增强程序代码健壮性。

</aside>

<aside>
💡 代码健壮性体现在：程序是否有完备的异常处理，能够保证在程序运行时遇到非法输入，系统崩溃，突然断网等意外时可以给出对应的错误提示，使程序正常退出。

</aside>

<aside>
💡 还要特别注意的一点是：这种方式仅应该用于处理可以纠正的错误，如输入数据不合规定

</aside>

- **语法**

```python
try:
	#可能出现异常的代码
except (Error1, Error2, Error3, ...) as e:
	#处理异常的代码
except [Exception]:
	#处理异常的代码

# -> Error: 异常类型，一个except代码块可以同时处理多种异常类型
# -> Exception : 表示所有异常类型，一般用在最后一个except块中
# 注意except和except Exception的作用是一样的，都是处理所有的异常类型
```

出现异常时，python会自动寻找最近的exception handler

实例：

```python
try:
    print(ss)
except (ZeroDivisionError, NameError) as e:
    print('出现了除0错误和访问未声明变量错误中的一种')
except:
    print('其他错误类型')

# output result
# 出现了除0错误和访问未声明变量错误中的一种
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
		print('Caught ValueError')
		
	except ZeroDivisionError:
		print('Division by zero')

# output result:
# Caught ValueError
# Division by zero
```

如果不设定错误类型，python会抓任意种类的错误。
这样做时应该非常小心，因为意外的编程错误可能被静默消除掉，无法发觉。

- **raise 命令**

> As a general rule, your program should "fail early, and fail loudly".
> 

使用这个指令直接产生一个错误从而可以直接跳转到except

可以插到try代码块下用于验证其他条件：

```python
while True:
    try:
        nb_of_games = int(input('How many games should I simulate? '))
        if nb_of_games <= 0:
            raise ValueError # 增加一个条件，如果不为正整数则产生ValueError
        print('Ok, will do!')
        break
    except ValueError:
        print('Your input is incorrect, try again.')
```

可以后接一串字符作为变量，效果如下：

```python
raise ValueError('Number must be > 0')

#--
Traceback (most recent call last):
  File "/home/main.py", line 1, in <module>
    raise ValueError('Number must be > 0')
ValueError: Number must be > 0
```

- **异常类型查看**

想看异常的详细信息，有四种方法：

1. e.args : 返回异常信息，元组
2. str(e)：返回异常信息，字符串
3. repr(e)：返回异常类型，异常信息
4. 直接打印e

```python
try:
    print(ss)
except Exception as e:
    print(e.args)  # ("name 'ss' is not defined",)
    print(str(e))  # name 'ss' is not defined
    print(repr(e))  # NameError("name 'ss' is not defined")
    print(e)  # name 'ss' is not defined
```

- **try…except…else**

`try...except..else`的使用和`try...except`相同，只不过多了`else`代码，`else`
中的代码只有当`try`中的代码块没有发现异常的时候才会调用。

else要和try…except配合使用，如果使用了else，则代码中不能没有except，否则会报错

```python
a = 1
while True:
    b = int(input('请输入除数：'))
    try:
        n = a/b
    except Exception:
        print('出现异常')
    else:
        print('程序正常执行')
        print(n)

# output result
#请输入除数：0
#出现异常
#请输入除数：1
#程序正常执行
#1.0
#请输入除数：2
#程序正常执行
#0.5

```

- **try…except…finally**

finally的功能：不管try中的代码是否有异常，最终都会调用finally中的代码。

finally可以结合`try...except`，`try...except...else`使用，也可以仅有`try`和`finally`。

```python
a = 1
b = 0
try:
    a/b
finally:
    print('finally')

# output result
#finally
#Traceback (most recent call last):
#  File "e:\code\python\py_study\tt.py", line 4, in <module>
#    a/b
#ZeroDivisionError: division by zero
```

由于没有except处理错误，python会抛出异常，但是你会发现，python在抛出异常之前先执行finally中的代码。

最后，还需要注意一点的是，**一定要避免在finally中编写return，raise等会终止函数的语句**。

# 五. 类的定义及使用

## 1.**类的基本用法**

```python
# 定义一个类
class Circle:
		def __init__(self, r, pi = 3.14):
			# 初始化类，必须要有
			# self指类本身
			# 如果是类内部的函数，它必须为第一个参数
			self.r = r
			self.pi = pi	
		def compute_area(self):
			# 必须传入self， 不在需要其他参数，因为初始化时已经传进来
			return self.pi * self.r ** 2

		def compute_perimteter(self):
			return self.pi * self.r * 2

# 类的使用
# 例如字符串
a = str('This is a string')
a = 'This is a string'

	# 初始化一个实例
Circle1 = Circle(2)
print('Area:' Circle1.compute_area(), 'perimeter:' Circle1.compute_perimteter())

Circle1 = Circle(2023, 3.1415926)
print('Area:' Circle1.compute_area(), 'perimeter:' Circle1.compute_perimteter())

	# 类的静态调用（一般不这么用）
Circle.compute_perimeter()
```

## 2.**类的完全用法**

```python
# 定义一个类
class Circle:
		def __init__(self, r, pi = 3.14):
			# 初始化类，必须要有
			# self指类本身
			# 如果是类内部的函数，它必须为第一个参数
			self.r = r
			self.pi = pi
			self.area = 0.0
			self.perimeter = 0.0
			# 计算面积
			self.compute_area()
			# 计算面积
			self.compute_perimeter()

		def compute_area(self):
			# 必须传入self， 不在需要其他参数，因为初始化时已经传进来
			self.area = self.pi * self.r ** 2 
			# 不再需要return

		def compute_perimteter(self):
			self.perimeter = self.pi * self.r * 2
		
		# 实现len()关键字
		def __len__(self):
			return self.r * 2

		def __str__(self):
			return f"The length is {2 * self.pi * self.r}"

		def __repr__(self):
			return 'This is name'

Circle1 = Circle(2)
print(len(Circle1))  # 4
print(Circle1)  # This is name
```

**`__str__()`** 方法是在对象被当作字符串使用的时候被调用，而 **`__repr__()`** 方法是在对象需要被表

示为程序员友好的字符串时被调用，例如在交互式终端中输出对象名或使用 **`repr()`** 函数时。

默认情况下，如果一个对象没有定义 **`__str__()`** 方法，那么在打印对象时会调用**`__repr__()`** 

方法来输出。在已有__str__情况下，如果调用 **`print()`** 打印对象，则会输出 **`__str__()`** 方法的

结果，如果直接在交互式终端中输入对象名或使用 **`repr()`** 函数，则会输出 **`__repr__()`** 方法的

结果

## 3.类定义exception

```python
class Example_error(Exception):
		pass

def function1(a):
		if a == 1:
			raise Example_error("出错“）

try:
	function(1)
except exception as ex:
	print(ex)
```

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

![Untitled](Principles%20of%20Programming(Python)/Untitled%203.png)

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

## 改代码的几种方式

- for和while相互改
- 改数据结构
- 封装函数
- 拆分函数
- 封装class
- 拆分class