# Javascript历史

>1995年5月,Brendan Eich加入Netscape后,被给了个几乎不可能的任务:10天内搞出一门新语言。公司要求这语言得看起来像Java,但要比Java简单。Eich对Java没兴趣,为了应付任务,他只用10天就把JavaScript设计出来了。
>
>因为设计时间太短,语言的细节考虑不够严谨,导致后来很长时间JavaScript写出来的程序混乱不堪。但这门匆忙诞生的语言,借鉴了C的语法、Java的类型系统、Scheme的函数式编程、Self的原型继承,竟然成了今天的主流。
>
>1997年,为了让JavaScript标准化,Netscape找到Ecma国际组织,组建了TC39技术委员会,发布了ECMA-262第一版规范,也就是ECMAScript 1.0。从此JavaScript有了正式的标准名字。
>
>但标准化进程并不顺利。ES4设计了十年,因为目标太激进,各方分歧严重,最终未能通过。1999年发布ES3后,直到2009年才推出ES5。中间停滞了十年。
>
>2005年Jesse James Garrett提出Ajax概念,让网页可以在不重新加载的情况下与服务器通信。
>
>2009年,Ryan Dahl开发出Node.js,让JavaScript可以在服务器端运行。前后端统一语言的梦想实现了。
>
>2015年,ES6发布,引入了类、箭头函数、Promise等大量新特性。JavaScript从一门十天匆忙设计的脚本语言,进化成了现代编程语言。
>
>引用自知乎@九幽三三

# 运行时环境

Javascript基于ECAM script标准，其语言核心、关键字、语法数据类型来自独立于任何环境的ECAM script

JavaScript Runtime Environment（JS 运行时环境），**是用于执行 JavaScript 代码的完整环境集合**—— 它不仅提供了 JavaScript 代码执行的 “容器”，还补充了 JavaScript 语言本身（ECMAScript 标准）没有包含的各类 API 和配套功能，让 JS 代码能够脱离纯语法层面，真正实现落地可用（比如操作 DOM、读写文件、发起网络请求等）。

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

## 声明变量

```jsx
var num = 3;
let myName;
const name = "Alice";

// 不定义和赋空值
const noExits = undefined;
const existButNothing = null;
```

**三种声明方式的的不同：**

`var`是旧的声明方式

- 在ES6之前是唯一的声明方式
- 能重复声明

- **作用域为整个函数**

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

- 若在全局声明（不在任何函数/块中），会成为全局变量。在整个文件（在浏览器中甚至跨文件，自动变成 `window.x`）都可访问。

`let`是ES6 引入的更推荐的方式

- **块级作用域（**在 `{}` 花括号里的作用范围，出了这个块就访问不到）
- 有暂时性死区
- 不能重复声明，更安全。

`const`是用于声明**常量**的关键字

- 同样是ES6引入的

- 一旦被赋值，就不能再被重新赋予新值
- 必须在声明时初始化
- 块级作用域：和let一样，const声明的变量具有块级作用域，只在当前代码块（如{}内）有效。
- **并非绝对不可变**
    - 对于基本数据类型（字符串、数字、布尔值等），`const` 声明的变量值不可变。
    - 对于引用数据类型（对象、数组等），`const` 保证的是变量指向的内存地址不变，但可以修改对象的属性或数组的内容。


## 数字和运算符

- `+`, `-`, `*`, `/`, `%`, `**`运算符与其他编程语言一致
- 运算优先级：与学校的数学课程相同，乘法和除法总是先完成，然后是加法和减法
- 结合型规则：同优先级运算符，总是从左到右进行计算（左结合性）
- `++`, `- -`, `+=`等操作与其他编程语言一致，`/`操作没有floor作用，会保留小数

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



## 数组

### 基本操作

```javascript
// 创建数组（可包含任意类型元素：字符串、数字、对象、变量、甚至其他数组）
let shopping = ["bread", "milk", "cheese", "hummus", "noodles"];
let emptyArray = new Array(); // 等价于 []

// 访问和修改元素（通过索引）
shopping[0];        // 返回 "bread"
shopping.at(-1);    // 返回 ”noodles“，索引
shopping[0] = "tahini"; // 修改第一个元素为 "tahini"

// 批量修改数组值
array.fill(value, start, end);
  // value：必需，要填充到数组中的值（可以是任意类型：数字、字符串、对象等）。
  // start：可选，填充的起始索引，默认值为 0。
  // end：可选，填充的结束索引（不包含该索引），默认值为数组长度。

// 获取数组长度（length属性）
shopping.length;    // 返回 5

// 排序
array.sort()
// 注意是基于字符串顺序排序，原地修改数组
// 数值升序排序方法
const triplet = [1, 2, 3].sort((a, b) => a - b);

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

对象是 JavaScript 中一种核心的数据类型，用于存储键值对（key-value pairs）的集合。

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

[点表示法](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/Scripting/Object_basics#%E7%82%B9%E8%A1%A8%E7%A4%BA%E6%B3%95)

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

[子命名空间](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/Scripting/Object_basics#%E5%AD%90%E5%91%BD%E5%90%8D%E7%A9%BA%E9%97%B4)

可以用一个对象来做另一个对象成员的值。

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

[括号表示法](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/Scripting/Object_basics#%E6%8B%AC%E5%8F%B7%E8%A1%A8%E7%A4%BA%E6%B3%95)

另外一种访问对象属性的方式是使用括号表示法（bracket notation），下方所示的[点表示法](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/Scripting/Object_basics#%E7%82%B9%E8%A1%A8%E7%A4%BA%E6%B3%95)：

```jsx
person.age;
person.name.first;
```

可以使用如下所示的括号表示法替代：

```jsx
person["age"];
person["name"]["first"];
```

这看起来很像访问一个数组的元素，并且基本上是相同的——使用关联了值的名称，而不是索引来选择元素。因此对象有时被称为**关联数组**——对象将字符串映射到值，而数组将数字映射到值。

点表示法通常优于括号表示法，因为它更简洁且更易于阅读。然而，在某些情况下你必须使用括号。例如，如果对象属性名称保存在变量中，则不能使用点表示法访问该值，但可以使用括号表示法访问该值。

[“this”的含义](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/Scripting/Object_basics#%E2%80%9Cthis%E2%80%9D%E7%9A%84%E5%90%AB%E4%B9%89)

你也许在我们的方法里注意到了一些奇怪的地方，看这个例子：

```jsx
const person1 = {
  name: "Chris",
  introduceSelf() {
    console.log(`你好！我是 ${this.name}。`);
  },
};

const person2 = {
  name: "Deepti",
  introduceSelf() {
    console.log(`你好！我是 ${this.name}。`);
  },
};
```

关键字 `this` 指向了当前代码运行时的对象——这里指对应 `person` 对象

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

[逻辑运算符：与、或、非](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/Scripting/Conditionals#%E9%80%BB%E8%BE%91%E8%BF%90%E7%AE%97%E7%AC%A6%EF%BC%9A%E4%B8%8E%E3%80%81%E6%88%96%E3%80%81%E9%9D%9E)

如果要测试多个条件，而不需要编写嵌套 `if...else` 语句，[逻辑运算符](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Operators)可以帮助你。当在条件中使用时，前两个执行以下操作：

- `&&`——逻辑与。允许你把两个或多个表达式连在一起，这样所有的表达式都必须单独求值为 `true`，整个表达式才会返回 `true`。
- `||`——逻辑或。允许你把两个或多个表达式连在一起，其中有一个或多个表达式单独求值为 `true`，整个表达式就会返回 `true`。

### [**switch 语句**](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/Scripting/Conditionals#switch_%E8%AF%AD%E5%8F%A5)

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

示例：

```jsx
const select = document.querySelector("select");
const para = document.querySelector("p");

select.addEventListener("change", setWeather);

function setWeather() {
  const choice = select.value;

  switch (choice) {
    case "sunny":
      para.textContent = "阳光明媚。穿上短裤吧！去海滩，或公园，吃个冰淇淋。";
      break;
    case "rainy":
      para.textContent = "外面下着雨；带上雨衣和雨伞，不要在外面呆太久。";
      break;
    case "snowing":
      para.textContent =
        "大雪纷飞，天寒地冻！最好呆在家里喝杯热巧克力，或者去堆个雪人。";
      break;
    case "overcast":
      para.textContent =
        "虽然没有下雨，但天空灰蒙蒙的，随时都可能变天，所以要带一件雨衣以防万一。";
      break;
    default:
      para.textContent = "";
  }
}
```

### [**三元运算符**](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/Scripting/Conditionals#%E4%B8%89%E5%85%83%E8%BF%90%E7%AE%97%E7%AC%A6)

如果条件为 `true` 则返回一个值/表达式，否则（`false`）返回另外一个。这在某些情况下是很有用的，如果你通过 `true`/`false` 条件来选择，这比 `if...else` 块占用的代码要少很多。

```jsx
condition ? 运行这段代码 : 否则，运行这段代码
```

例如

```jsx
const greeting = isBirthday
  ? "小王生日快乐，祝你有个美好的一天！"
  : "小王早上好。";
```

### &&和||的使用、短路求值

- 在JavaScript / Python / Ruby中：`&&` 和 `||` 返回的是实际的操作数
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

还可以依据&&和||的特性将if写进一行中

```jsx
// Thanks to the && operator, it's possible to write
// a short version of a one-liner if:
condition && runSomething();

// which is a single line equivalent to
if (condition) {
	runSomething();
}
```

# 循环语句

### For循环

```jsx
for (initializer; condition; final-expression) {
  // 要运行的代码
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

# 函数

```jsx
let value;

// An anonymous function
value = (param1, param2) => {
  console.log(param1, param2);
};

// A normal function
value = function(param) {
  console.log('param = ', param);
};

// Function can be defined without assigning it
// to a variable, in that case, it hoists
function foo(bar) {
  // If number, adds 1 to it, otherwise concatenates it
  return bar + 1;
}

// Calling a function
const result = foo(10);
value(result); // Prints 'param = 11'

// A big integer number
value = BigInt(9007199254740991);
```

- 函数可以被赋值给变量

### 匿名函数

```jsx
(function () {
  alert("你好");
});
```

这就是所谓的**匿名函数**，因为它没有名字。当一个函数希望接收另一个函数作为参数时，你经常会看到匿名函数。在这种情况下，函数参数通常作为匿名函数传递。

示例：

普通的事件监听代码：

```jsx
function logKey(event) {
  console.log(`You pressed "${event.key}".`);
}

textBox.addEventListener("keydown", logKey);
```

使用匿名函数

```jsx
textBox.addEventListener("keydown", function (event) {
  console.log(`You pressed "${event.key}".`);
});
```

### 箭头函数

> 匿名函数的一种简洁形式
> 

传递这样一个匿名函数，你可以使用另一种形式，即**箭头函数**。

```jsx
textBox.addEventListener("keydown", (event) => {
  console.log(`You pressed "${event.key}".`);
});
```

如果函数只接受一个参数，可以省略参数周围的括号：

```jsx
textBox.addEventListener("keydown", event => {
  console.log(`You pressed "${event.key}".`);
});
```

如果函数只包含一行 `return` 语句，也可以省略圆括号和 `return` 关键字，隐式地返回表达式。在下面的示例中，我们使用 `Array` 的 [`map()`](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/Array/map) 方法将原始数组中的每个值加倍：

```jsx
const originals = [1, 2, 3];

const doubled = originals.map(item => item * 2);

console.log(doubled); // [2, 4, 6]
```

建议使用箭头函数，因为它们可以使你的代码更简短、更易读。

### 作用域

所有函数的最外层被称为**全局作用域**。在全局作用域内定义的值可以在任意地方访问。（这一点和python类似）

**命名冲突**

```html
<!-- Excerpt from my HTML -->
<script src="first.js"></script>
<script src="second.js"></script>
<script>
  greeting();
</script>
```

```jsx
// first.js
const name = "Chris";
function greeting() {
  alert(`Hello ${name}: welcome to our company.`);
}
```

```jsx
// second.js
const name = "Zaptec";
function greeting() {
  alert(`Our company is called ${name}.`);
}
```

只能访问到 `first.js` 文件中的 `greeting()` 函数（第二个函数会被忽略）。此外，（在 `second.js` 文件中）试图给 `name` 变量赋一个新值时会导致错误，因为它已经用 `const` 声明过了，所以无法重新赋值。

将部分代码锁定在函数中避免了这样的问题，并被认为是最佳实践。

### **头等函数（First-Class Functions）**

一个语言如果支持“头等函数”，意味着函数可以像普通值一样被对待，具体表现为：

| **能力** | **示例** |
| --- | --- |
| ✅ 赋值给变量 | `const fn = () => { ... };` |
| ✅ 作为参数传递 | `setTimeout(() => { ... }, 1000);` |
| ✅ 作为函数返回值 | `function createAdder(x) { return (y) => x + y; }` |
| ✅ 存储在数据结构中 | `const tasks = [fn1, fn2];` 或 `obj.method = fn;` |

JavaScript 完全支持这些操作，所以它的函数是“头等公民”。

比如：

```jsx
type Fmtr = (str: string) => string;

function brackets(str: string) {
  return `(${str})`;
}

function fullstop(str: string) {
  return `${str}.`;
}

function sayHi(name: string, format: Fmtr) {
  return `Hello, ${format(name)}!`;
}

const result = sayHi('Hayden', brackets) + ' -- ' + sayHi('Hayden', fullstop);
console.log(result);
```

另外它的箭头函数版本：

```jsx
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

### map

**`map`** 是数组的一个高阶函数，用于对数组中的每个元素执行指定的操作，并返回一个新数组。

是定义在 `Array.prototype` 上的方法，可调用它的对象主要是数组，其他的转成数组调用

**可调用对象列表**：

- 数组 (Array) - 最常用
- 类数组对象 - 具有 `length` 属性和索引元素的对象
- Set (需要先转换为数组)
- Map (需要先转换为数组)
- 字符串 (需要先转换为数组或使用 Array.from)
- NodeList (DOM 集合)
- Arguments 对象



**代码示例**：

```jsx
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



**语法结构**

```javascript
const newArray = array.map(function callback(currentValue[, index[, array]]) {
    // 返回新值的表达式
}[, thisArg])
```

- 其callback的参数有三：

  - `currentValue`：当前正在处理的元素（必选）
  - `index`：当前元素的索引（可选）
  
  - `array`：原数组本身（可选）
  
- `thisArg` （可选）：执行  callback  函数时，函数内部  this  所指向的对象。



**特性**：

- 不会修改原数组，返回一个新的数组

- 新数组的长度一定与原数组一致

- 要有返回值：回调函数中通常需要进行return。如果不写return，新数组会是undifined

- 回调函数表达式返回你希望在新数组中出现的值（通常是基于原元素计算出的新值）

- 自动处理稀疏数组
  
    ```jsx
    const sparse = [1, , 3]; // 中间有空位
    const result = sparse.map(x => x * 2); // [2, <1 empty item>, 6]
    ```
    
- 支持链式调用
  
    ```jsx
    const result = [1, 2, 3, 4, 5]
      .map(x => x * 2)        // [2, 4, 6, 8, 10]
      .filter(x => x > 5)     // [6, 8, 10]
      .map(x => x.toString()); // ['6', '8', '10']
    ```
    



### filter

`filter`是定义在 `Array.prototype` 上的方法原型上的一个高阶函数

**`filter`** 用于从集合中筛选出满足条件的元素，返回一个新的集合。



**代码示例**：

```jsx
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



**语法结构**

```javascript
const newArray = array.filter(function callback(element[, index[, array]]){
    // 返回新值的表达式
}[, thisArg])
```

- 其**`callback`**用于测试每个元素的函数，返回 `true` 表示保留该元素，`false` 表示排除。
  - `element`（必选）：当前正在处理的数组元素
  - `index`（可选）：当前元素的索引
  - `array`（可选）：调用 `filter` 的原数组
- thisArg （可选）：执行  callback  函数时，函数内部  this  所指向的对象。



**特性**：

- 不改变原数组，返回一个新的数组
- 回调函数必须返回布尔值或可转为布尔值的表达式，用于判断是否保留该元素
- 自动**跳过**空槽

  ```javascript
  > array = [1, , 3];
  > array.filter(a => a > 2);
  [ 3 ]
  ```
- 如果没有任何元素满足条件，返回一个空数组



### reduce

**`reduce`** 用于将数组缩减为单个值，通过对每个元素执行一个"累积"函数来实现。

```tsx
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

### some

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



# 闭包(**Closure)**

闭包（closure）是一个函数以及其捆绑的周边环境状态（lexical environment，词法环境）的引用的组合，它是第一等函数的一个具体应用。

**闭包的实质就是在将函数作为值传递（或返回）的过程中，该函数“记住”并持续访问其词法作用域（lexical environment）中的变量环境。这个被“捕获”的变量环境会随着函数一起被保留，即使外部函数已经执行完毕。**

闭包捕获的环境包括：

- 外部函数的参数
- `let` / `const` 声明的变量
- `var` 声明的变量（函数作用域）
- 外部声明的函数

**来自COMP6080的一个例子：**

```tsx
<body>
    <button id="createTimer">Create timer!</button>
    <div id="timers">
    </div>
</body>

<script type="text/javascript">
let times = [];
document.getElementById('createTimer').addEventListener('click', () => {
    const newTimer = document.createElement('div');
    times.push(0);
    const index = times.length - 1;
    newTimer.innerText = times[index];
    setInterval(() => {
        times[index]++;
        newTimer.innerText = times[index];
    }, 1000);
    document.getElementById('timers').appendChild(newTimer);
    console.log('Clicked!');
});
</script>
```

以上代码中的按钮可在网页中创建多个计时，它使用times数组储存各个计时器的时间

为了代码更具有可读性：

```tsx
<body>
    <button id="createTimer">Create timer!</button>
    <div id="timers">
    </div>
</body>

<script type="text/javascript">
const createTime = () => {
    let time = 0;
    return {
        getTime: function () {
            return time;
        },
        incTime: function () {
            time++;
        }
    }
};

document.getElementById('createTimer').addEventListener('click', () => {
    const thisTimer = createTime();
    const newTimer = document.createElement('div');
    const updateText = () => newTimer.innerText = thisTimer.getTime();
    setInterval(() => {
        thisTimer.incTime();
        updateText();
    }, 1000);
    updateText();
    document.getElementById('timers').appendChild(newTimer);
});
</script>
```

这段代码中的getTime和incTime都在调用其外层的createTime中的变量 `let time = 0;` ，即使外层函数已经执行完毕，这个变量作为环境一并被打包在了传递过来的函数中。

# import/export modules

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

javascript中导出很灵活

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

2.使用default导出时，只能导出一个默认函数，可重新命名

```jsx
// math.js
export default function(a, b) {
  return a + b;
}

// 或（函数有名字，但导出时仍视为默认）
export default function add(a, b) {
  return a + b;
}

// or at other place
export default function;
export default add;

// main.js
import myAdd from './math.js';     // 名字随便取！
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

# linting

## JS早期特点

第一个为用于网景公司的Navigator打造的版本仅耗时10天完成，Brendan Eich对于其愿景也与现在完全不同

早期JS有很多粗糙的边缘（rough edges），语言特性不完善。

In 2008, Douglas Crockford released Javascript: The Good Parts, which detailed the parts of Javascript we should be using, and the parts we should throw away.

Most idiomatic Javascript code can trace its foundations back to this book.

## linting的概念

Linting is a method of static code analysis.

Linting is not a compiler, It does not attempt to compile or run your code.

It takes the code you write as an input, and analyses it in
place to find errors.

**ESLint is now the Javascript industry standard.**

其主要处理这两个方面：

- Possible errors
- Best practices + styling enforcement.

具体的检查规则有：

- 缩紧空格数
- 命名规则-驼峰
- 无法触及的代码- return后的部分
- var的使用
- 未定义或在定义前使用的变量
- 未使用的变量和函数（类似于rust的检查）
- ……