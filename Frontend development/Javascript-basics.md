# Javascript历史

>1995年5月，Brendan Eich 加入 Netscape 后，被指派了一个几乎不可能的任务：在10天内搞出一门新语言。公司要求这语言得看起来像 Java，但要比 Java 简单。Eich对 Java 没兴趣，为了应付任务，他只用10天就把 JavaScript 设计出来了。因为设计时间太短，语言的细节考虑不够严谨，导致后来很长时间里 JavaScript 写出来的程序混乱不堪。这门匆忙诞生的语言，借鉴了C的语法、Java的类型系统、Scheme的函数式编程、Self的原型继承，竟然成了今天的主流。
>
>1997年,为了让 JavaScript 标准化，Netscape 找到 Ecma 国际组织，组建了 TC39 技术委员会，发布了 ECMA-262 第一版规范，也就是 ECMAScript 1.0。从此 JavaScript 有了正式的标准名字。但标准化进程并不顺利。ES4设计了十年，因为目标太激进，各方分歧严重，最终未能通过。1999年发布ES3后，直到2009年才推出ES5，中间停滞了十年。
>
>2005年Jesse James Garrett提出 Ajax 概念，让网页可以在不重新加载的情况下与服务器通信。
>
>2009年Ryan Dahl开发出 Node.js，让 JavaScript 可以在服务器端运行，前后端统一语言的梦想实现了。
>
>2015年ES6发布，引入了类、箭头函数、Promise等大量新特性。JavaScript从一门十天匆忙设计的脚本语言，进化成了现代编程语言。
>
>知乎@九幽三三

# 运行时环境

Javascript基于ECAM script标准，其语言核心、关键字、语法数据类型来自独立于任何环境的ECAM script。

JS 运行时环境（JavaScript Runtime Environment），**是用于执行 JavaScript 代码的完整环境集合**—— 它不仅提供了 JavaScript 代码执行的 “容器”，还补充了 JavaScript 语言本身（ECMAScript 标准下）没有包含的各类 API 和配套功能，让 JS 代码能够脱离纯语法层面，真正实现落地可用（比如操作 DOM、读写文件、发起网络请求等）。

在不同的宿主环境（runtime environments）下可以基于环境提供的API运行，主要有：

- **浏览器端运行时环境（Browser-side Runtime）**
  - 支撑 JS 在网页浏览器中运行，实现对网页的交互控制、DOM 操作等前端功能
  - 提供了浏览器专属 API，最核心的包括：
    - DOM API：用于操作网页文档对象模型（如创建元素、修改内容、绑定点击事件）
    - BOM API：用于操作浏览器窗口本身（如跳转页面、获取浏览器信息、操作 Cookie）
    - 网络请求 API：如`fetch()`、`XMLHttpRequest`，用于发起前后端数据交互

- **服务器端 / 独立运行时环境（Server-side/Standalone Runtime）**
  - 支撑 JS 脱离浏览器，在服务器、本地终端等环境运行，实现后端接口开发、本地文件操作、脚本自动化等功能
  - 最典型、最常用的是 **Node.js**
  - 提供了服务器 / 本地环境专属 API，核心包括：
    - `fs`模块：用于读写本地文件、操作文件夹；
    - `http`/`https`模块：用于创建 HTTP 服务器、发起后端网络请求；
    - `os`模块：用于获取操作系统信息；
    - `path`模块：用于处理文件路径。

# 类型系统

## 类型总览

- 原始类型（Primitive Types）
  - `Number`

  - `String`

  - `Boolean`

  - `Undefined` - 已声明未定义

  - `Null` - 空值

  - `symbol`（ES6 引入）— 唯一且不可变的值，常用于对象属性键

  - `bigint`（ES2020 引入）— 表示任意精度的整数，例如：`123n`

- 对象类型
  - `Object`

  - `Array`

  - `Function` — 函数（也是对象） 

  - `Date` — 日期对象 
  - `RegExp` — 正则表达式 
  - `Map`, `Set`, `WeakMap`, `WeakSet`（ES6 新增） 
  - `Promise` — 用于异步操作
  - `Error` 及其子类（如 `TypeError`, `ReferenceError` 等） 
  - `ArrayBuffer`, `TypedArray`（如 `Int8Array`, `Float32Array` 等）—— 用于处理二进制数据
  - `Proxy`, `Reflect`（元编程） 
  - `globalThis`（全局对象，如浏览器中的 `window`，Node.js 中的 `global`）

## 获取类型

`typeof`运算符可以返回一个值的数据类型。

```javascript
typeof 123 // "number"
typeof '123' // "string"
typeof false // "boolean"
typeof undefined  // "undefined"

function f() {}
typeof f  // "function"

typeof window // "object"
typeof {} // "object"
typeof [] // "object"
typeof null // "object"
```

## 声明变量

```jsx
var num = 3;
let myName;
const name = "Alice";

// 不定义和赋空值
let noExits = undefined;  // 等同于let noExits;
const existButNothing = null;
```

## 三种声明方式

`var`是旧的声明方式

- 在ES6之前是唯一的声明方式

- 能重复声明

- **函数作用域**：在整个函数中都可用

  - 若在全局声明（不在任何函数/块中），会成为全局变量。在整个文件（在浏览器中甚至跨文件，自动变成 `window.x`）都可访问

- 有变量提升（即声明会被移动到作用域顶部，但赋值不会）

  - ```javascript
    function example() {
      if (true) {
        console.log('在顶部x: ', x);  // 输出“在顶部x:  undefined”
        var x = 10; // 使用 var 声明
        let y = 5;  // 使用 let 声明
      }
      console.log('函数内x: ',  x);  // 输出“函数内x: 10”
      console.log('函数内y: ',  y);  // 会在终端报错：ReferenceError: y is not defined
    }
    
    example();
    ```

  - 变量提升（hoisting）：JavaScript 引擎的工作方式是，先解析代码，获取所有被声明的变量，然后再一行一行地运行。这造成的结果，就是所有的变量的声明语句，都会被提升到代码的头部。第一个`console.log()`输出`undefined`，原因是代码实际的运行顺序如下：

    ```javascript
    var x;
    console.log('在顶部x: ', x);  // 输出“在顶部x:  undefined”
    x = 10;
    ```

`let`是ES6 引入的更推荐的方式

- **块级作用域（**在 `{}` 花括号里的作用范围，出了这个块就访问不到）
- 有暂时性死区：从进入作用域到变量声明完成之前的区域
- 不能重复声明，更安全。

`const`是用于声明**常量**的关键字

- 同样是ES6引入的

- 一旦被赋值，就不能再被重新赋予新值
- 必须在声明时初始化
- 块级作用域：和let一样，const声明的变量具有块级作用域，只在当前代码块（如{}内）有效。
- **并非绝对不可变**
    - 对于基本数据类型（字符串、数字、布尔值等），`const` 声明的变量值不可变。
    - 对于引用数据类型（对象、数组等），`const` 保证的是变量指向的内存地址不变，但可以修改对象的属性或数组的内容。

## 数值

Javascript内部，所有的数字都是以64位浮点数的形式储存

```javascript
1 === 1.0  // true
```

`NaN`是JS的特殊值，表示“非数字”（Not a Number）。根据 ECMAScript 规范和 IEEE 754 浮点数标准，`NaN` 被定义为“不等于任何值，包括它自身”，`NaN === NaN`的结果是false，需要使用`isNaN`方法来判断一个值是否为`NaN`。

`Number.isNaN(val)`是更推荐的判断一个值是否为`NaN`的方法（ES6 新增）。其严格判断，只有当值确实是 `NaN` 时才返回 `true`，不会进行类型转换。

`parseInt`方法用于将字符串转为整数，还可以进行进制转换

`parseFloat`方法用于将一个字符串转为浮点数

`isFinite`方法返回一个布尔值，表示某个值是否为正常的数值

## 运算符

- `+`, `-`, `*`, `/`, `%`, `**`运算符与其他编程语言一致
- 运算优先级：与学校的数学课程相同，乘法和除法总是先完成，然后是加法和减法
- 结合型规则：同优先级运算符，总是从左到右进行计算（左结合性）
- `++`, `--`, `+=`等操作与其他编程语言一致，`/`操作没有floor作用，会保留小数

**比较运算符**

| 运算符 | 名称 | 作用 | 示例 |
| --- | --- | --- | --- |
| === | 严格等于 | 测试左右值是否相同。 | 5 === 2 + 4 |
| !== | 严格不等于 | 测试左右值是否不相同。 | 5 !== 2 + 3 |
| < | 小于 | 测试左值是否小于右值。 | 10 < 6 |
| > | 大于 | 测试左值是否大于右值。 | 10 > 20 |
| <= | 小于或等于 | 测试左值是否小于或等于右值。 | 3 <= 2 |
| >= | 大于或等于 | 测试左值是否大于或等于右值。 | 5 >= 4 |

`==`和`===`都是有效的，不同之处在于：

- `==`（宽松相等/抽象相等）
  - **会进行类型转换**后再比较
  - 如果类型不同，会尝试转换为相同类型再比较
  - 有时会导致意外的结果
  
- `===`（严格相等）
  - **不会进行类型转换**
  - 如果类型不同，直接返回 `false`
  - 比较更严格、更可预测


使用`==`导致的奇怪的结果：

```javascript
let value = 10;
let anotherValue = '10';

// 使用宽松相等检查（即 '=='），两个变量会被视为持有相同的值
console.log(value == anotherValue); // 输出 'true'

// 使用严格相等检查（即 '==='），结果将表明这两个存储的值是不同的
console.log(value === anotherValue); // 输出 'false'

// 与隐式类型转换进行比较可能会导致相当奇怪的结果，因此应尽可能避免这种情况
const str = '[object Object]';
const obj = { catsSay: 'meow', dogsSay: 'woof' };
console.log(str == obj); // 输出 'true' ¯\_(ツ)_/¯
console.log(str === obj); // 输出 'false'
```

## 字符串

字符串定义方式：

```jsx
const single = '单引号';        // 使用单引号
const double = "双引号";        // 使用双引号
const greeting = `你好，${name}`;     // 使用反引号（模板字符串）。嵌入变量时只能使用反引号

// 模板字符串自动保留换行
const newline1 = `终于有一天，
你知道了必须做的事情，而且开始……`;

// 普通字符串需用 \n 表示换行
const newline2 = "终于有一天，\n你知道了必须做的事情，而且开始……";
```



### 字符串操作

```javascript
// 获取字符串长度（length属性）
let browserType = "mozilla";
browserType.length;  // 返回 7（UTF-16 码元数量）

// 索引
// 字符串可被视为字符数组，所以可以使用数组的方括号运算符索引
browserType[0];

// 遍历
// 可以用索引和迭代器两种方式
const str = "hello";
// 索引
for (let i =0; i < str.length; i++){
  console.log(str[i]);
}
// 迭代器
for (const char of str) {
  console.log(char);
}

// 切片（slice方法）
browserType.slice(0, 3); // 返回 "moz"：从索引0开始，到索引3（不包含）
browserType.slice(2); // 返回 "zilla"：从索引2开始直到字符串末尾

// 分割成数组
String.prototype.split("")；     // 字符串原型，仅能在在字符串上使用

// 数组聚合成字符串
const arr = ['apple', 'banana', 'orange'];
const str = arr.join(', ');
console.log(str); // "apple, banana, orange"

// 搜索子字符串（indexOf方法）
browserType.indexOf("zilla"); // 返回 2：子串首次出现的起始索引
browserType.indexOf("vanilla"); // 返回 -1：未找到子串

// 替换子字符串（replace方法）
browserType.replace("moz", "van"); // 返回 "vanilla"
// 注意：
	// 原字符串不变，需赋值才能更新变量
  // 仅替换第一个匹配项

// '+'可以连接字符串
const greeting = "你好";
const name = "克里斯";
console.log(greeting + "，" + name);  // "你好，克里斯"

// 支持自动类型转换
const name = "Front ";
const number = 242;
console.log(name + number);           // "Front 242"
```



### 字符串转换为整数

**parseInt**

`parseInt`函数将其第一个参数转换为一个字符串，并对该字符串进行解析，然后返回一个整数或 `NaN`。

语法：

```javascript
parseInt(string, radix);
```

- `string`：要被解析的值。如果参数不是一个字符串，则将其转换为字符串。字符串开头的空白符将会被忽略。
- `radix`（可选）：从 2 到 36 的整数，表示进制的基数。
  - 例如指定 16 表示被解析值是十六进制数。如果超出这个范围，将返回 NaN。
  - 假如指定 0 或未指定，基数将会根据字符串的值进行推算

其行为顺序：

1. 隐式转换：如果传入的不是字符串，先隐式转换为字符串
2. 去掉前置空格：去除字符串开头的空白字符（包括空格、制表符 `\t`、换行符 `\n` 等）
3. 识别并剥离正负号：如果开头是 `+` 或 `-`，记录符号并将其从解析文本中剥离（`-` 会使最终结果为负数），解析剩余部分。未找到符号则跳过这步。
4. 确定进制：
   1. 如果未指定，默认使用10进制
   2. 如果指定了 `radix`（2~36 之间的整数），直接使用该进制
   3. 如果剩余文本以 `"0x"` 或 `"0X"` 开头，使用 16 进制，并剥离 `"0x"` 前缀
5. 按进制逐字解析：
   1. 从左到右依次读取字符
   2. 自动处理前导 0：前导 `0` 自然被作为数值 0 累加，相当于自动忽略前导0
   3. 按进制进行解析
6. 截断：
   1. 如果没有解析出任何有效数字，如开头遇到的第一个字符即位非法字符，返回 `NaN`
   2. 在遇到不是指定 `radix` 参数中的数字时，忽略该字符以及所有后续字符，返回到该点为止已解析的整数值，加上解析出的符号，返回数值。

在古老的 JavaScript 实现中（ES3 及更早），以 0 开头的数字（如 "070"）会被默认当作 8 进制解析。但 ES5 规章已经明确废除了这一行为。现在的标准下，除了 "0x" 解析为 16 进制外，其余带前导 0 的字符串（如 "010"）均按 10 进制解析，结果为 10。不过显示指定进制仍是推荐的做法。

在遇到小数时（如43.21），parseInt 将数字截断为整数值，因为.是非法字符。但不推荐使用此特性来取整，应使用专门的Math.floor()等函数来完成。此外，截断会导致隐式使用科学计数法的数字转换出错，以及在配合Array.prototype.map使用时出现传参错误的问题，这一特性更适合用于剥离单位（如 `24px` → `24`）。



使用示例：

```javascript
// 以下转换返回15
parseInt("0xF", 16);
parseInt("015", 10);
parseInt(15.99, 10);

// 以下转换返回NaN
parseInt("Hello", 8); // 不是数值
parseInt("546", 2); // 非有效二进制数字
```



### 数字转换为字符串

```javascript
// 使用 String() 函数
let num = 123;
let str = String(num);
console.log(str); // "123"
```

```javascript
// 使用 toString() 方法
let num = 123;
let str = num.toString();
console.log(str); // "123"

// toString可以接收一个参数，用于指定转换的进制
let hex = num.toString(16);
console.log(hex); // "7b"
```



## 数组

数组本质上是一种特殊的对象，任何类型的数据都可以放入数组

```javascript
const array1 = [1, 2, 3];

typeof array1  // "object"

Object.keys(array1);  // ["0", "1", "2"]
```

JavaScript 数组的存储方式不是固定的，引擎会根据使用模式动态优化。对于密集数组会连续储存，对于稀松数组（有空洞）或者由超大索引、`delete`命令、频繁扩容和非数字键触发的情况，采用采用**哈希表/字典结构**存储，在内存中**零散分配**，不连续。

### 基本操作

```javascript
// 创建数组（可包含任意类型元素：字符串、数字、对象、变量、甚至其他数组）
let shopping = ["bread", "milk", "cheese", "hummus", "noodles"];
let emptyArray = new Array(); // 等价于 []

// 获取数组长度（length属性）
shopping.length;    // 返回 5
```

```javascript
// 访问和修改元素（通过索引）
shopping[0];        // 返回 "bread"
shopping.at(-1);    // 返回 ”noodles“，.at()支持负索引，ES2022最新特性
shopping[0] = "tahini"; // 修改第一个元素为 "tahini"

// 在数组末尾操作：push（添加）和 pop（删除）
let myArray = ["Manchester", "London", "Liverpool", "Birmingham", "Leeds", "Carlisle"];
myArray.push("Cardiff");                // 添加一个元素，返回新长度 7
myArray.push("Bradford", "Brighton");   // 可一次添加多个元素
myArray.pop();                          // 删除最后一个元素并返回它（"Brighton"）

// 在数组开头操作：unshift（添加）和 shift（删除）
myArray.unshift("Glasgow");             // 在开头添加元素，返回新长度
myArray.shift();                        // 删除第一个元素并返回它（"Glasgow"）

// 注意：
// - push() / unshift() 返回新数组的 length
// - pop() / shift() 返回被移除的元素（空数组调用时返回 undefined）
// - 所有这四个方法都会原地修改原数组
```

```javascript
// 删除元素
const arr = [1, 2, 3, 4, 5];
arr.splice(2, 1);  // [1, 2, 4, 5]， 从索引为2的位置删1个
arr.splice(1, 2);       // [1, 5]，从索引为1的位置删2个
// 不推荐使用delete，会在删除元素的位置留下空洞，变成慢数组

// 批量修改数组值
array.fill(value, start, end);
  // value：必需，要填充到数组中的值（可以是任意类型：数字、字符串、对象等）。
  // start：可选，填充的起始索引，默认值为 0。
  // end：可选，填充的结束索引（不包含该索引），默认值为数组长度。
```

```javascript
// 排序
array.sort()
// 注意是基于字符串顺序排序，原地修改数组
// 数值升序排序方法
const triplet = [1, 2, 3].sort((a, b) => a - b);

// ECMAScript 2023 (ES14)中有另一种较新的方法 toSorted() ，它不会修改原始数组，而是返回一个排序后的新数组。
const sortedArray = array.toSorted([compareFunction]);

// 反转顺序
array.reverse();
// 示例
> newArray = [1,2,3,4];
[ 1, 2, 3, 4 ]
> newArray.reverse();
[ 4, 3, 2, 1 ]
```



### 在数组中查找一个元素

```javascript
// indexOf() - 返回索引位置。重复元素只返回找到的第一个
const array = [10, 20, 30, 40];
console.log(array.indexOf(30));  // 2
console.log(array.indexOf(50));  // -1 (不存在)

// includes() - 是否存在
const array = [1, 2, 3, 4, 5];
console.log(array.includes(3));  // true
console.log(array.includes(6));  // false
```



### 向数组中插入一个元素

**array.splice( )**

语法：

```javascript
array.splice(start, deleteCount, item1, item2, ...)
```

- start：开始操作的索引位置
- deleteCount（可选）：要删除的元素个数
- item1, item2...（可选）：要添加的元素

splice不仅能用来删除元素，还可以插入元素

```javascript
// 添加元素
const colors = ['red', 'blue'];
colors.splice(1, 0, 'yellow', 'green');  // 在索引1位置添加元素，deleteCount设为0
console.log(colors); // ['red', 'yellow', 'green', 'blue']

// 替换元素
const nums = [10, 20, 30, 40];
nums.splice(1, 2, 25, 35);  // 从索引1开始，删除2个元素，再添加新元素
console.log(nums); // [10, 25, 35, 40]
```



### 对数组切片

- 单个参数时，代表从参数对应的索引到数组结束（包含最后一个元素）
- 使用负数索引时，末尾元素的索引从-1开始（与Python一致）
- 切片对象是一份浅拷贝

```javascript
const arr = [0, 1, 2, 3, 4, 5];

// 从开始到索引3（不包括3）
console.log(arr.slice(0, 3));  // [0, 1, 2]

// 从索引2到结束
console.log(arr.slice(2));     // [2, 3, 4, 5]

// 全部
console.log(arr.slice());      // [0, 1, 2, 3, 4, 5]

// 最后3个元素
console.log(arr.slice(-3));    // [3, 4, 5]

// 从倒数第4个到倒数第2个
console.log(arr.slice(-4, -1)); // [2, 3, 4]
```



### 同时获取索引和元素

使用`Array.entries`返回迭代器

```javascript
// JavaScript - entries()
const arr = ['a', 'b', 'c'];
for (const [index, value] of arr.entries()) {
    console.log(index, value);
}
// 0 'a'
// 1 'b'
// 2 'c'
```



## 对象(Object)

对象是 JavaScript 的核心和最重要的数据类型，用于存储键值对（key-value pairs）的集合。

对象是JS中最原始的哈希表，在处理纯字符串键时效率很高。有以下限制：

- 键的类型必须是字符串或 Symbol
- 没有内置方法来获取大小
- 默认包含原型链，可能在迭代时导致意外的结果
- 在频繁增删键值情况下，性能不如Map

一个对象由许多的成员组成，每一个成员都拥有一个名字（如 `name`、`age`）和一个值（如 `['Bob', 'Smith']`、`32`）。每一组名字/值必须由逗号分隔开，并且名字和值之间由冒号分隔，语法规则如下所示：

```jsx
const objectName = {
  member1Name: member1Value,
  member2Name: member2Value,
  member3Name: member3Value,
};
```

- 键通常是**字符串**或**Symbol 类型**
    - 字符串键：最常见的形式，可以是直接写的标识符（如 `name`）或字符串字面量（如 `"name"`）
    - Symbol 键：ES6 新增的 Symbol 类型值，用于创建唯一的键名，避免属性名冲突
    - 如果使用非字符串 / 非 Symbol 类型的值作为键，JavaScript 会自动将其转换为字符串
        - 数字 `123` 会转为 `"123"`，布尔值 `true` 会转为 `"true"`
- 值可以是任何数据类型（字符串、数字、布尔值、函数、甚至其他对象等）



读取对象有两种方法，点表示法和方括号表示法

**点表示法**

对象的名字表现为一个**命名空间**（namespace）。当你想访问对象内部的属性或方法时，命名空间必须写在第一位。然后输入一个点，紧接着是你想要访问的目标——可以是简单属性的名字，或者是数组属性的一个子元素，又或者是对象的方法调用。如下所示：

```jsx
const person = {
  name: ["Bob", "Smith"],
  age: 32,
  bio: function () {
    console.log(`${this.name[0]} ${this.name[1]} 现在 ${this.age} 岁了。`);
  },
  introduceSelf: function () {
    console.log(`你好！我是 ${this.name[0]}。`);
  },
};

person.name;
person.name[0];
person.age;
person.bio();
```

嵌套和链式调用：可以用一个对象来做另一个对象成员的值。

```jsx
const person = {
  name: {
    first: "Bob",
    last: "Smith",
  },
  // …
};
```

需要访问这些属性，只需要链式的再使用一次点表示法，像这样：

```jsx
person.name.first;
person.name.last;
```

**括号表示法**

可以使用如下所示的括号表示法获取对象属性：

```jsx
person["age"];
person["name"]["first"];
```

- **使用括号表示法时，键名必须包裹在引号里**，否则会被当作变量处理
- 对象属性名称保存在变量中时不能使用点表示法访问该值，应使用方括号表示法访问该值

### 基本操作

```javascript
const person = {
  name: 'Alice',
  age: 30,
  city: 'Beijing',
  job: 'Engineer'
};

// 赋值
person.name = 'John';

// 获取对象的所有keys
const keys = Object.keys(person);

// 是否存在（检查的是key）
'job' in person;  // true

// 遍历
for (var k in person) {
  console.log('key：', k);
  console.log('value：', person[k]);
}

// 删除
delete person.city;
person.city  // undifined
```



## JSON

随着互联网发展，JSON（JavaScript Object Notation）已不仅仅局限于 JavaScript 或前后端开发场景，它已经成为了一种**跨语言、跨平台、通用的数据交换格式标准**。

除**Web 开发**，在**系统集成、数据存储、API 设计**领域也广泛应用。

- Java , Python, Go, C#, Ruby, PHP, Node.js, PostgreSQL, MySQL, MongoDB等都内置了或通过成熟库支持 JSON 的解析和生成。
- 许多工具使用 JSON 作为配置文件格式（如 `tsconfig.json`, `package.json`，`Kubernetes`, `Docker Compose`等）。



**语法结构**

JSON只有两种基本结构：

1. **键值对的集合**（对象）：用花括号 `{ }` 包裹。
2. **值的有序列表**（数组）：用方括号 `[ ]` 包裹。

```javascript
// 语法示例
{
  "key": value,
  "key1": [value1, value2]
}
```

JSON有一些语法规定：

- 键必须使用双引号包裹
- 双引号是强制的：无论是键（Key）还是字符串类型的值（Value）使用引号，都必须使用双引号 `"`，不能用单引号 `'`。
- 逗号分隔：除了最后一个，每个键值对后都需要跟一个逗号

值的类型：除字符串以外，其他的类型不需要双引号包裹

- **字符串**：`"Hello"`

- **数字**：`123` 或 `29.99`

- **布尔值**：`true` 或 `false`

- **空值**：`null`

- **对象或数组**：实现数据的嵌套。



**格式转换**

在实际开发中，JSON需要被传输和使用，所以它常在两种状态之间切换：

- **对象状态 (Object)**：在编程语言（如 JavaScript 或 Python）内存中，方便我们通过 `data.name` 这种方式读取数据。

- **字符串状态 (String)**：在网络上传输时，它必须变成一段**纯文本**。

与之对应的两个操作是：

- **反序列化 (Deserialization)**：把收到的字符串“还原”成对象，以便程序处理。
  - **变字符串**：`JSON.stringify(obj)`

- **序列化 (Serialization)**：把内存中的对象“拍扁”成字符串，以便发送给别人。
  - **变回对象**：`JSON.parse(str)`



## map和set

均是ES6引入的内置数据结构

**Map**是一个标准的哈希表实现，且：

- 键的类型无限制：可以使用任意类型作为键（包括对象、函数、`null`、`undefined`、原始类型等），而不只是字符串 / Symbol
- 保持插入顺序：遍历`Map`时，会按照键值对的插入顺序返回结果，这是很多哈希表实现不具备的特性
- 可直接获取长度：通过`size`属性快速获取键值对数量，无需手动统计
- 无原型链污染：不会继承 Object 的原型属性（如`toString`、`hasOwnProperty`），避免键名冲突
- 提供丰富的操作方法

```javascript
// 新建map
const map = new Map();

// 常用操作
// 查找访问
map.get(key)      // O(1)
map.has(key)      // O(1)

// 获取所有key,value
map.keys()
map.values()

// 遍历map, O(n)
for (const [key, value] of map) {
  console.log(`${key}: ${value}`);
}

// 插入/更新
map.set(key, value)      // O(1)

// 清空
map.clear()      // O(n)

// 删除
map.delete(key)      // O(1)

// 大小
map.size             // O(1) - Map内部维护了size属性
```

**Set**本质是哈希表的一种特殊变体（可以理解为 “键和值相同的哈希表”），其：

- 存储唯一值，自动去重，插入重复值会被忽略
- 支持任意类型的值（同`Map`，包括对象、函数等）
- 保持插入顺序（这点与Python显著不同，其Set是无序的），提供`size`属性和丰富方法（`add()`、`has()`、`delete()`、`clear()`）

```jsx
// 新建Set
const set = new Set();

// 常用操作
// 查找访问
set.has(value)      // O(1)

// 遍历Set, O(n)
for (const value of set) {
  console.log(value);
}

// 插入
set.add(value)      // O(1) - 仅当值不存在时添加

// 清空
set.clear()      // O(n)

// 删除
set.delete(value)      // O(1)

// 大小
set.size             // O(1) - Set内部维护了size属性

// 获取所有值
set.values()        // 返回迭代器
Array.from(set)     // 转换为数组

// 示例用法
const set = new Set();
set.add('one');
set.add('one'); // 'one'不会被重复添加
console.log(set.has('one')); // 输出 'true'
```

## 类型转换

```jsx
let value = 10;

// 字符串
let strValue = value.toString();
// or: let strValue = value + '';

// 数字
let numValue = parseInt(strValue, 10);
// or: let numValue = parseFloat(strValue);
// or: let numValue = +strValue;

let bigIntValue = BigInt(numValue);
// or: let bigIntValue = BigInt(strValue);

let numValue = Number(bigIntValue);
// or: let numValue = parseInt(bigIntValue, 10);
```

Javascript中存在自动类型转换：

- “+”可以触发数字转字符串转换，以将两者拼接成字符串
  
    ```jsx
    console.log(5 + "5");        // "55" (数字转字符串)
    console.log("Hello " + 123); // "Hello 123"
    ```
    
- “+”以外的运算符触发字符串转数字：
  
    ```jsx
    console.log("10" - 2);       // 8 (字符串转数字)
    console.log("10" * "2");     // 20 (字符串转数字)
    console.log("10" / "2");     // 5 (字符串转数字)
    console.log("10" - "2");     // 8 (字符串转数字)
    ```
    
- 松散相等 (==)
  
    ```jsx
    console.log(5 == "5");       // true (字符串转数字)
    console.log(0 == false);     // true (布尔转数字)
    console.log(null == undefined); // true (特殊规则)
    console.log("" == false);    // true (空字符串和false都转成0)
    ```
    
- …



# 条件语句

### If…else…

```jsx
if (condition) {
  /* 条件为真时运行的代码 */
} else {
  /* 否则，运行其他的代码 */
}
```

逻辑运算符：与、或、非

如果要测试多个条件，使用嵌套的 if...else 语句有些繁琐。逻辑运算符可以帮助你。当在条件中使用时，前两个执行以下操作：

- `&&`：逻辑与，允许把两个或多个表达式连在一起，所有的表达式都必须单独求值为 `true`，整个表达式才会返回 `true`。
- `||`：逻辑或，允许把两个或多个表达式连在一起，其中有一个或多个表达式单独求值为 `true`，整个表达式就会返回 `true`。
- `!`：逻辑非，反转一个布尔值。

### switch 语句

```jsx
switch (expression) {
  case choice1:
    // 运行这段代码
    break;

  case choice2:
    // 否则，运行这段代码
    break;

  // 包含尽可能多的情况

  default:
    // 此外，仅运行这段代码
    break;
}
```

上面代码根据变量`expression`的值，选择执行相应的`case`。如果所有`case`都不符合，则执行最后的`default`部分。需要注意的是，每个`case`代码块内部的**`break`语句不能省去**，否则会接下去执行下一个`case`代码块，而不是跳出`switch`结构。

### 三元运算符

如果条件为 `true` 则返回一个值/表达式，否则（`false`）返回另外一个。可以被视为`if...else...`的简写形式，同时比 `if...else` 块占用的代码要少很多。

```jsx
condition  ?  条件为真运行这段代码  :  条件为假运行这段代码
```

例如

```jsx
const greeting = isBirthday
  ? "小王生日快乐，祝你有个美好的一天！"
  : "小王早上好。";
```

### 短路求值、&&和||的使用

- 在JavaScript / Python / Ruby中：`&&` 和 `||` 返回的是参与运算的实际值（或表达式）
- 在C / C++ / Java / C#中：`&&` 和 `||` 返回布尔值（`true` 或 `false`）

**短路求值（Short-circuit evaluation）**：

- 几乎所有支持 `&&` 和 `||` 的语言都支持短路求值：
    - `A && B`：如果 `A` 为假，就不会计算 `B`
    - `A || B`：如果 `A` 为真，就不会计算 `B`

```jsx
// Additionally, you can use lazy || and && operators
condition && ifTrue() || ifFalse();

//作用等同于上面的三元运算符
```

可以依据&&和||的特性将`if`写进一行中

```jsx
// 短路求值写法
condition && runSomething();

// 等价于这段if语句
if (condition) {
	runSomething();
}
```

# 循环语句

### For循环

```javascript
for (initializer; condition; final-expression) {
  // 要运行的代码
}

// 对于迭代对象循环
for (item of something) {
  item += 1;
}
```

```jsx
for (var i = 0; i < 100; i++) {
  ctx.beginPath();
  ctx.fillStyle = "rgba(255,0,0,0.5)";
  ctx.arc(random(WIDTH), random(HEIGHT), random(50), 0, 2 * Math.PI);
  ctx.fill();
}
```

可以使用`break` 语句结束循环，`continue` 语句结束当前轮次的迭代

### while循环

```jsx
initializer
while (condition) {
  // 要运行的代码

  final-expression
}
```

```jsx
var i = 0;

while (i < cats.length) {
  if (i === cats.length - 1) {
    info += "and " + cats[i] + ".";
  } else {
    info += cats[i] + ", ";
  }

  i++;
}
```

do while语句

```jsx
initializer
do {
  // 要运行的代码

  final-expression
} while (condition)
```

```jsx
var i = 0;

do {
  if (i === cats.length - 1) {
    info += "and " + cats[i] + ".";
  } else {
    info += cats[i] + ", ";
  }

  i++;
} while (i < cats.length);
```

区别在于退出条件是一切都包含在括号中，而后面是一个 while 关键字。在 do ... while 循环中，花括号中的代码总是在检查之前运行一次，以查看是否应该再次执行（在 while 和 for 中，检查首先出现，因此代码可能永远不会执行）。

### 标签语句（label）

一个相对冷门但很有用的特性，通常和 `break` 和 `continue` 语句一起使用，用来跳出复杂的循环结构，解决多层嵌套循环的控制问题

**基本语法**

```javascript
labelName: statement
```

与continue配合使用，跳到指定循环的下一次迭代

```javascript
outerLoop: for (let i = 0; i < 3; i++) {
    for (let j = 0; j < 3; j++) {
        if (i === 1 && j === 1) {
            console.log(`跳过 i=1,j=1`);
            continue outerLoop; // 跳到外层循环的下一次迭代
        }
        console.log(`i=${i}, j=${j}`);
    }
}
// 输出：
// i=0, j=0
// i=0, j=1
// i=0, j=2
// i=1, j=0
// 跳过 i=1,j=1
// i=2, j=0
// i=2, j=1
// i=2, j=2
```

与break配合使用，跳出到指定位置

```javascript
outerLoop: for (let i = 0; i < 5; i++) {
    for (let j = 0; j < 5; j++) {
        if (i * j > 10 && i * j % 2 === 0) {
            console.log(`找到：i=${i}, j=${j}, 乘积=${i*j}`);
            break outerLoop; // 直接跳出外层循环
        }
    }
}
// 找到后就完全停止了
```

# 函数

```jsx
// 使用function声明函数，最普通的声明方式
function foo(bar) {
  return bar + 1;
}

// 函数可以赋值给变量，等号右侧是一个匿名函数
var print = function(s) {
  console.log(s);
};
```

### 匿名函数

匿名函数不设定函数名，语法更加简洁，一般在需要将函数作为参数传递时使用。

```jsx
// 示例
const greeting = function () {
  alert("你好");
};

// 不使用匿名函数的事件监听器
function logKey(event) {
  console.log(`You pressed "${event.key}".`);
}

textBox.addEventListener("keydown", logKey);

// 改用匿名函数
textBox.addEventListener("keydown", function (event) {
  console.log(`You pressed "${event.key}".`);
});
```

### 箭头函数

> 匿名函数的一种简洁形式
> 

匿名函数的写法可以进一步简化：省略function增加箭头，即**箭头函数**。

```javascript
textBox.addEventListener("keydown", (event) => {
  console.log(`You pressed "${event.key}".`);
});
```

如果函数只接受一个参数，包裹参数的括号也可以一并省略。

```javascript
textBox.addEventListener("keydown", event => {
  console.log(`You pressed "${event.key}".`);
});
```

如果函数只包含一行 `return` 语句，也可以省略圆括号和 `return` 关键字，隐式地返回表达式。

```jsx
const originals = [1, 2, 3];

const doubled = originals.map(item => item * 2);

console.log(doubled); // [2, 4, 6]
```

建议使用箭头函数，因为它们可以使你的代码更简短、更易读。

### 作用域

- 所有函数的最外层被称为**全局作用域**。在全局作用域内定义的变量是全局变量（global variable），可以在任意地方访问。（这一点和python类似）

- 在函数内部定义的变量外部无法读取，称为“局部变量”（local variable）。

- 函数内部定义的变量，会在该作用域内覆盖同名全局变量。

### 参数

**传递方式**

- 对于原始类型的值（数值，字符串，布尔值等），传递方式是按值传递（passes by value）。此时在函数内对于参数的修改不会影响到外部。

- 如果参数是复合类型的值（数组、对象、其他函数等），传递方式是传址传递（pass by reference）。此时传入的是原始值的地址，函数内部的修改会影响到原始值。

  - 整体替换除外。参数值实际上是参数的地址，重新赋值让参数指向新的地址，传入的原地址不受影响

    ```javascript
    var obj = [1, 2, 3];
    
    function f(obj_in) {
      obj_in = [2, 3, 4];
    }
    
    f(obj);
    obj  //  [1, 2, 3]
    ```

**参数省略**

- 有多个参数的函数，提供过多或过少的参数一般不会报错
  - 传入的参数数量多于定义的个数时，多余的会被忽略（仍然可以使用arguments 对象读取）。
  - 传入的参数数量少于定义的个数时，省略掉的参数值为`undefined`。

如果要省略靠前的参数，给定靠后的参数，需要显示传入`undifined`

```javascript
function f(a, b) {
  return a;
}

f( , 1) // SyntaxError: Unexpected token ,(…)
f(undefined, 1) // undefined
```

### **头等函数**

First-Class Functions。一个语言如果支持“头等函数”，意味着函数可以像普通值一样被对待，具体表现为：

| **能力** | **示例** |
| --- | --- |
| 赋值给变量 | `const fn = () => { ... };` |
| 作为参数传递 | `setTimeout(() => { ... }, 1000);` |
| 作为函数返回值 | `function createAdder(x) { return (y) => x + y; }` |
| 存储在数据结构中 | `const tasks = [fn1, fn2];` 或 `obj.method = fn;` |

JavaScript 完全支持这些操作，它的函数是“头等公民”。

示例：

```typescript
type Fmtr = (str: string) => string;

const brackets = (str: string) => `(${str})`;
const fullstop = (str: string) => `${str}.`;
const sayHi = (name: string, format: Fmtr) => `Hello, ${format(name)}!`;

const result = sayHi('Hayden', brackets) + ' -- ' + sayHi('Hayden', fullstop);
console.log(result);
```

# 高阶函数

高阶函数的定义是，满足一下要求之一的函数：

- 接收一个或多个函数作为参数
- 返回一个函数作为结果

## map

**`map`** 是数组的一个高阶函数，用于对数组中的每个元素执行指定的操作，并返回一个新数组。它是定义在 `Array.prototype` 上的方法，可调用它的对象主要是数组，其他的转成数组调用

**可调用对象列表**：

- 数组 (Array) - 最常用
- 类数组对象 - 具有 `length` 属性和索引元素的对象
- Set (需要先转换为数组)
- Map (需要先转换为数组)
- 字符串 (需要先转换为数组或使用 Array.from)
- NodeList (DOM 集合)
- Arguments 对象



**语法结构**

```typescript
const newArray = array.map(function callback(currentValue[, index[, array]]) {
    // 返回新值的表达式
}[, thisArg])
```

- 其callback的参数有三：

  - `currentValue`：当前正在处理的元素（必选）
  - `index`：当前元素的索引（可选）

  - `array`：原数组本身（可选）

- `thisArg` （可选）：执行  callback  函数时，指定函数内部  this  所指向的对象。主要是为兼容早期的普通函数设计的，现代 JavaScript 开发中几乎很少被使用。箭头函数是目前更为优雅的替代方案，这个参数对箭头函数无效。



**特性**：

- 不会修改原数组，返回一个新的数组

- 新数组的长度一定与原数组一致

- 要有返回值：回调函数中通常需要进行return。如果不写return，新数组会是undifined

- 回调函数表达式返回你希望在新数组中出现的值（通常是基于原元素计算出的新值）

- 自动处理稀疏数组

  ```javascript
  const sparse = [1, , 3]; // 中间有空位
  const result = sparse.map(x => x * 2); // [2, <1 empty item>, 6]
  ```

- 支持链式调用

  ```javascript
  const result = [1, 2, 3, 4, 5]
    .map(x => x * 2)        // [2, 4, 6, 8, 10]
    .filter(x => x > 5)     // [6, 8, 10]
    .map(x => x.toString()); // ['6', '8', '10']
  ```



**代码示例**：

```typescript
// 不使用map
const tutors = [
  'Simon',
  'Teresa', 
  'Kaiqi',
  'Michelle'
];

const shout = function(str: string) {
  return `${str.toUpperCase()}!!!`;
};

const newList = [];
for (const tutor of tutors) {
  const newTutor = shout(tutor);
  newList.push(newTutor);
}

console.log(newList);

// 改用map
const tutors = [
  'Simon',
  'Teresa',
  'Kaiqi', 
  'Michelle'
];

const shout = function(str: string) {
  return `${str.toUpperCase()}!!!`;
};

const newList = tutors.map(shout);
console.log(newList);
```



## forEach

> "我只要遍历做点事情，不需要返回任何东西"

**`forEach`** 是定义在 `Array.prototype` 上的一个高阶函数，用于遍历数组中的每个元素并执行指定的操作。

它与`map`的不同是`forEach`仅用于执行"副作用"操作，而不像另外几个Array上的高阶函数一样产生新数据，其返回值是`undifined`



**语法结构**：

```typescript
array.forEach(function callback(currentValue[, index[, array]]) {
    // 执行操作
    // 不需要写 return语句，即使写了 return 依然会被forEach忽略，返回值仍为undefined
}[, thisArg])
```

- callback参数：
  - `currentValue`（必选）：当前正在处理的元素
  - `index`（可选）：当前元素的索引
  - `array`（可选）：原数组本身
- `thisArg`（可选）：执行 `callback` 函数时，指定 `this` 指向的对象。现代开发中很少使用。



**特性**：

- 不返回新数组：返回值为 undefined
- 不能中途退出：无法使用 break 或 return 提前终止循环（return 仅退出当前回调，相当于 continue）
- 不修改原数组，但若修改 callback 中的对象引用，会影响原数组
- 自动跳过空槽，稀疏数组中空槽不会被遍历
- 支持链式调用，但因为没有返回值，通常是链式调用中的最后一步



**代码示例**

```typescript
// 使用 forEach 打印每个元素
const tutors = ['Simon', 'Teresa', 'Kaiqi', 'Michelle'];

// 方式1：直接传入函数
tutors.forEach(function(tutor) {
  console.log(tutor.toUpperCase());
});

// 方式2：使用箭头函数（更现代）
tutors.forEach(tutor => {
  console.log(`Hello, ${tutor}!`);
});

// 实际应用场景：批量操作 DOM、记录日志、发送请求等
const marks = [65, 72, 81, 40, 56];
let total = 0;
marks.forEach(mark => {
  total += mark;  // 累加副作用
});
console.log(total); // 314
```



## filter

`filter`是定义在 `Array.prototype` 上的方法原型上的一个高阶函数。它用于从集合中筛选出满足条件的元素，返回一个新的集合。



**语法结构**

```javascript
const newArray = array.filter(function callback(element[, index[, array]]){
    // 返回新值的表达式
}[, thisArg])
```

- 其callback用于测试每个元素的函数，返回 true 表示保留该元素，false 表示排除。
  - `element`（必选）：当前正在处理的数组元素
  - `index`（可选）：当前元素的索引
  - `array`（可选）：调用 `filter` 的原数组
- thisArg （可选）：执行  callback  函数时，指定函数内部  this  所指向的对象。主要是为兼容早期的普通函数设计的，现代 JavaScript 开发中几乎很少被使用。箭头函数是目前更为优雅的替代方案，这个参数对箭头函数无效。



**特性**：

- 不改变原数组，返回一个新的数组
- 回调函数必须返回布尔值或可转为布尔值的表达式，用于判断是否保留该元素
- 自动跳过空槽

  ```javascript
  > array = [1, , 3];
  > array.filter(a => a > 2);
  [ 3 ]
  ```
- 如果没有任何元素满足条件，返回一个空数组



**代码示例**：

```javascript
// 不使用filter
const marks = [65, 72, 81, 40, 56];
const isPass = function(mark: number) {
  return mark >= 50;
};

const newList = [];
for (const mark of marks) {
  if (isPass(mark)) {
    newList.push(mark);
  }
}
console.log(newList);

// 使用filter
const marks = [65, 72, 81, 40, 56];
const isPass = function(mark: number) {
  return mark >= 50;
};

const newList = marks.filter(isPass);
console.log(newList);
```



## reduce

**reduce** 是定义在 Array.prototype 上的一个高阶函数，用于将数组“归约”为一个单一结果。

它通过对数组中的每个元素执行一个“累积函数”（accumulator function），不断叠加计算结果，最终返回一个值。

与 map / filter 不同的是：

- map → 返回**等长新数组**
- filter → 返回**筛选后的新数组**
- reduce → 返回**任意类型的单个结果**（不一定是数组）



**reduce 是函数式编程核心工具**

是“最底层抽象”，map和filter是特定模式的 reduce。都可以通过reduce来实现。



**可调用对象列表**

与 map / filter 一样，定义在 Array.prototype 上，因此：

- 数组 (Array)
- 类数组对象（可用 Array.from() 转换后调用）
- Set（需先转数组）
- Map（需先转数组）
- 字符串（需转换）
- NodeList
- Arguments 对象

**代码示例**

```typescript
type Student = {
  name: string;
  mark: number;
};

const students: Student[] = [
  { name: 'Amy', mark: 55 },
  { name: 'Bob', mark: 43 },
  { name: 'Cap', mark: 34 },
  { name: 'Dex', mark: 23 },
];

const sum = (prev: number, curr: Student) => {
  return prev + curr.mark;
};

const single = students.reduce(sum, 0);
console.log(single);
```

执行过程相当于：

```
第一次: prev = 0,   curr = {Amy,55}  => 55
第二次: prev = 55,  curr = {Bob,43}  => 98
第三次: prev = 98,  curr = {Cap,34}  => 132
第四次: prev = 132, curr = {Dex,23}  => 155
```



**语法结构**

```javascript
const result = array.reduce(function callback(accumulator, currentValue, currentIndex, array) {
  // 返回新的累积值
}, initialValue);
```

callback 参数说明：

- accumulator（必选）：上一次回调返回的值（累计值）

- currentValue（必选）：当前正在处理的元素

- currentIndex（可选）：当前元素索引

- array（可选）：原数组


map和filter在回调函数后的第二个参数一般不用写，而reduce的推荐写法是始终提供第二个参数 initialValue，更安全和清晰。

initialValue 为回调函数的accumulator提供一个初始的值，

- 如提供了initialValue，则回调函数的accumulator为initialValue，currentValue从数组第一个值开始迭代
- 如不提供，则accumulator使用数组的第一个元素，currentValue 从第二个元素开始迭代
- 若不提供且数组为空会报错



特性

- 不会修改原数组
- 返回值类型完全由你控制
- 可返回：number / string / object / array / boolean 等任意类型
- 必须显式 return 累积值，否则 accumulator 会变成 undefined
- 支持链式调用
- 自动跳过稀疏数组的空槽（行为与 map 类似）



## some

1. **按顺序迭代**：从数组的第一个元素开始，按索引顺序依次检查
2. **对每个元素执行回调函数**：判断是否满足条件
3. **一找到就停止**：只要有一个元素返回 `true`，**立即停止迭代**，返回 `true`
4. **都不符合返回false**：如果所有元素都返回 `false`，在迭代完整个数组后，返回`false`

```javascript
const matrix = [
  [1,1,1],
  [1,0,1],
  [1,1,1]
];

// 非常实用的情况，验证矩阵的列是否包含0
const firstColZero = matrix.some(row => row[0] === 0);  // 第一列是否有0
```

与之相对的另一种方式是`array.every()`



# 闭包

闭包（closure）是第一等函数的一个具体应用，指的是一个函数以及其捆绑的周边环境状态（lexical environment，词法环境）的引用的组合。其表现是在将函数作为值传递（或返回）的过程中，该函数“记住”并持续访问其词法作用域中的变量环境。这个被“捕获”的变量环境会随着函数一起被保留，即使外部函数已经执行完毕。



闭包捕获的环境包括：

- 外部函数的参数
- 外部声明的函数
- `let` / `const` 声明的变量
- `var` 声明的变量（函数作用域）



闭包的主要应用有：

- 获取函数内部的变量
- 被捕获的变量持续存在
- 以及类似Class一样封装对象的私有属性和方法。

**获取函数内部的变量**

JS默认的作用域下，函数内部可以获得相对于它的全局变量，但是其内部的值无法被外部访问。通过在函数内部定义函数，借助闭包可以完成函数外部对于内部变量的获取

```javascript
function f1() {
  var n = 999;
  function f2() {
    console.log(n);
  }
  return f2;
}

var result = f1();
result(); // 999
```

上例中，`f2`的闭包包含了`f1`中声明的变量，`f1`的参数（本例没有），`f1`中声明的其他函数（本例没有）。

**被捕获的变量会持续存在并可以被修改**

```javascript
function createIncrementor(start) {
  return function () {
    return start++;
  };
}

var inc = createIncrementor(5);

inc() // 5
inc() // 6
inc() // 7
```

正常情况下，createIncrementor 函数执行完后应该销毁，但是由于闭包的存在`start`持续存在于内存中。常用于计时器

**封装对象的私有属性和私有方法**

```javascript
function Person(name) {
  var _age;
  function setAge(n) {
    _age = n;
  }
  function getAge() {
    return _age;
  }

  return {
    name: name,
    getAge: getAge,
    setAge: setAge
  };
}

var p1 = Person('张三');
p1.setAge(25);
p1.getAge() // 25
```

行为模式类似于类，每次调用`person`都会创新新的闭包。内存消耗较大，滥用会造成网页性能问题。

比较：以上同样的person对象，创建100个，使用class会有100个实例数据和2个方法，使用闭包会有100个实例数据和200个方法。



# 导入和导出模组

**导入**

在Nodejs环境下：

```jsx
// built in
require('fs');

// external package
require('express');

// own file
require('./iib.js');
import {a, b} from "./file.js";
```

require是同步解析的



**导出**

Javascript中导出很灵活

1.最简单的在函数上导出，可使用多个，但不可重命名

```jsx
// math.js
export function add(a, b) {
  return a + b;
}

export function subtract(a, b) {
  return a - b;
}

// main.js
import { add, subtract } from './math.js';
```

2.只能导出一个默认(default)函数，在他处引入时可重新命名

```jsx
// math.js
export default function(a, b) {
  return a + b;
}

// 或（函数有名字，但导出时仍视为默认）
export default function add(a, b) {
  return a + b;
}

// or at other place in the file
export default function;
export default add;

// main.js
import myAdd from './math.js';     // 名字随便取，也不需要大括号包裹
```

3.批量导出，可以重命名

```jsx
// math.js
function multiply(a, b) { return a * b; }
function divide(a, b) { return a / b; }

export { multiply, divide };               // 导出
export { multiply as mul, divide as div }; // 重命名导出

// main.js
import { multiply, divide } from './math.js';
import { mul, div } from './math.js'; // 使用重命名
```



Last updated: 27/07/2026
