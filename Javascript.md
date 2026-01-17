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

## 声明变量

```jsx
let myName;
let myAge;
const name = "Alice";
const noExits = undefined;
const existButNothing = null;
```

初始化变量

```jsx
myName = "Chris";
myAge = 37;
// 或者
let myName = "Chris"; // 最常用
```

另一种声明方式

```jsx
var myName = "Chris";
var myName = "Bob";
```

`var`是旧的声明方式，

- **作用域为整个函数**
- 有变量提升（即声明会被移动到作用域顶部，但赋值不会）
- 能重复声明。

`let`是ES6 引入的推荐方式

- **块级作用域（**在 `{}` 花括号里的作用范围，出了这个块就访问不到）
- 有暂时性死区
- 不能重复声明，更安全。

`const`是用于声明**常量**的关键字

- 一旦被赋值，就不能再被重新赋予新值
- 必须在声明时初始化
- 块级作用域：和let一样，const声明的变量具有块级作用域，只在当前代码块（如{}内）有效。
- **并非绝对不可变**
    - 对于基本数据类型（字符串、数字、布尔值等），`const` 声明的变量值不可变。
    - 对于引用数据类型（对象、数组等），`const` 保证的是变量指向的内存地址不变，但可以修改对象的属性或数组的内容。

## 类型总览

[Number](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/Scripting/Variables#number)

与其他编程语言不同，在 JavaScript 中你不需要声明一个变量的类型。当你给一个变量数字赋值时，不需要用引号括起来。

```jsx
let myAge = 17;
```

[String](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/Scripting/Variables#string)

字符串是文本的一部分。当你给一个变量赋值为字符串时，你需要用单引号或者双引号把值给包起来，否则 JavaScript 将会把这个字符串值理解成别的变量名。

```jsx
let dolphinGoodbye = "So long and thanks for all the fish";
```

[Boolean](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/Scripting/Variables#boolean)

Boolean 的值有 2 种：true 或 false。它们通常被用于在适当的代码之后，测试条件是否成立。举个例子，一个简单的示例如下：

```jsx
let iAmAlive = true;

```

然而实际上通常是以下用法：

```jsx
let test = 6 < 3;
```

这是使用“小于”操作符（<）来测试 6 小于 3。正如你所料的，将会返回`false`，因为 6 并不小于 3！在这个课程中，以后你将会学到许多有关操作符的知识。

[Array](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/Scripting/Variables#array)

数组是一个单个对象，其中包含很多值，方括号括起来，并用逗号分隔。尝试在你的控制台输入以下行：

```jsx
let myNameArray = ["Chris", "Bob", "Jim"];
let myNumberArray = [10, 15, 40];
```

当数组被定义后，你可以使用如下所示的语法来访问各自的值，例如下行：

```jsx
myNameArray[0]; // should return 'Chris'
myNumberArray[2]; // should return 40
```

[Object](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/Scripting/Variables#object)

对象是 JavaScript 中一种核心的数据类型，用于存储键值对（key-value pairs）的集合。

尝试在你的控制台输入以下行：

```jsx
let dog = { name: "Spot", breed: "Dalmatian" };
```

要检索存储在对象中的信息，可以使用以下语法：

```jsx
dog.name;
```

检查变量类型

JavaScript 中有一个称为 [`typeof`](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Operators/typeof) 的运算符。输入如下所示的两行：

```jsx
typeof myInt;
typeof myFloat;
```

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

你可能会看到有些人在他们的代码中使用 `==` 和 `!=` 来判断相等和不相等，这些都是 JavaScript 中的有效运算符，但它们与 `===`/`!==` 不同，前者测试值是否相同，但是数据类型可能不同，而后者严格测试值和数据类型是否相同。严格的测试往往导致更少的错误，**所以我们建议你使用这些严格的版本。**

比如说使用”==”导致的奇怪的结果：

```jsx
let value = 10;
let anotherValue = '10';

// With a loose equality check (aka '=='), two variables
// are considered as holding identical values
console.log(value == anotherValue); // Prints 'true'

// With a strict equality check (aka '==='), the result
// will indicate that the stored values are different
console.log(value === anotherValue); // Prints 'false'

// Comparing with an implicit type case can result
// in a pretty weird outcome and should be avoided
// when possible
const str = '[object Object]';
const obj = { catsSay: 'meow', dogsSay: 'woof' };
console.log(str == obj); // Prints 'true' ¯\_(ツ)_/¯
console.log(str === obj); // Prints 'false'

// For more information, please check out these pages:
// https://mdn.io/Equality_comparisons_and_sameness
// http://ecma-international.org/ecma-262/5.1/#sec-11.9.3
```

## 字符串

在 JavaScript 中，你可以选择单引号（`'`）、双引号（`"`）或反引号（```）来包裹字符串。以下所有方法都可以：

```jsx
const single = '单引号';
const double = "双引号";
const backtick = `反引号`;

console.log(single);
console.log(double);
console.log(backtick);
```

模板字符串会保留源代码中的换行符，因此你可以编写跨越多行的字符串

```jsx
const newline = `终于有一天，
你知道了必须做的事情，而且开始……`;
console.log(newline);
// 或者
const newline = "终于有一天，\n你知道了必须做的事情，而且开始……";
console.log(newline);
```

### 字符串操作

**嵌入变量**

类似于python的格式化打印f’{x}‘或者shel的变量

```jsx
const greeting = `你好，${name}`;
console.log(greeting); // "你好，克里斯"

const joined = `${one}${two}`;
```

注意此时只能使用反引号```包裹字符串，双引号和单引号会使其失效。

**连接字符串**

与python类似

```jsx
const greeting = "你好";
const name = "克里斯";
console.log(greeting + "，" + name); // "你好，克里斯"
```

以浏览器会自动将数字转换为字符串，并将两个字符串连接起来。

```jsx
const name = "Front ";
const number = 242;
console.log(name + number); // "Front 242"
```

[**获得字符串的长度**](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/Scripting/Useful_string_methods#%E8%8E%B7%E5%BE%97%E5%AD%97%E7%AC%A6%E4%B8%B2%E7%9A%84%E9%95%BF%E5%BA%A6)

这很简单 — 你可以很轻松的使用 [`length`](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/String/length) 属性。尝试输入以下的两行代码：

```jsx
let browserType = "mozilla";
browserType.length;
```

这个结果应该返回一个数字：7，因为"mozilla"的长度为 7 个字符。

**索引**

```jsx
browserType[0];
browserType[browserType.length - 1];
```

**切片**

当你知道字符串中的子字符串开始的位置，以及想要结束的字符时，[`slice()`](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/String/slice)可以用来提取 它。尝试以下：

```jsx
browserType.slice(0, 3);
```

这时返回"moz"——第一个参数是开始提取的字符位置，第二个参数是提取的最后一个字符的后一个位置。所以提取从第一个位置开始，直到但不包括最后一个位置。

```jsx
browserType.slice(2); //从2的索引位置到最后
```

**搜索指定子字符串**

找出一个较小的字符串是否存在于一个较大的字符串中（我们通常会说一个字符串中存在一个子字符串）。这可以使用[`indexOf()`](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/String/indexOf)方法来完成

```jsx
browserType.indexOf("zilla"); //2
browserType.indexOf("vanilla"); //-1 未找到
```

[**替换字符串的某部分**](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/Scripting/Useful_string_methods#%E6%9B%BF%E6%8D%A2%E5%AD%97%E7%AC%A6%E4%B8%B2%E7%9A%84%E6%9F%90%E9%83%A8%E5%88%86)

```jsx
browserType.replace("moz", "van"); // moz -> van
```

## 数组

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

```javascript
const arr = [0, 1, 2, 3, 4, 5];

// 从开始到索引3（不包括3）
console.log(arr.slice(0, 3));  // [0, 1, 2]

// 从索引2到结束
console.log(arr.slice(2));     // [2, 3, 4, 5]

// 全部(浅拷贝)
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



**创建一个数组**

```jsx
let shopping = ["bread", "milk", "cheese", "hummus", "noodles"];
shopping;
```

可以将任何类型的元素存储在数组中 - 字符串，数字，对象，另一个变量，甚至另一个数组。

**访问和修改**

```jsx
shopping[0];
// returns "bread"
shopping[0] = "tahini";
```

**获取长度**

```jsx
sequence.length;
// should return 7
```

**添加和删除数组项**

在数组末尾添加或删除一个项目，我们可以使用 [`push()`](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/Array/push) 和 [`pop()`](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/Array/pop)。

```jsx
let myArray = [
  "Manchester",
  "London",
  "Liverpool",
  "Birmingham",
  "Leeds",
  "Carlisle",
];

myArray.push("Cardiff");
myArray;
myArray.push("Bradford", "Brighton");
myArray;
myArray.pop();
```

[`unshift()`](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/Array/unshift) 和 [`shift()`](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/Array/shift) 从功能上与 [`push()`](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/Array/push) 和 [`pop()`](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/Array/pop) 完全相同，只是它们分别作用于数组的开始，而不是结尾。

**join和split**

```jsx

let myData = "Manchester,London,Liverpool,Birmingham,Leeds,Carlisle";
let myArray = myData.split(",");
myArray;

let myNewString = myArray.join(",");
myNewString;
```

类似的还有toString

```jsx
let dogNames = ["Rocket", "Flash", "Bella", "Slugger"];
dogNames.toString(); //Rocket,Flash,Bella,Slugger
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

// 常用操作，以下均是O(1)时间复杂度
// 查找访问
map.get(key)
map.has(key)

// 插入/更新
map.set(key, value)

// 删除
map.delete(key)

// 大小
map.size             // O(1) - Map内部维护了size属性
```

**Set**本质是哈希表的一种特殊变体（可以理解为 “键和值相同的哈希表”），其：

- 存储唯一值，自动去重，插入重复值会被忽略
- 支持任意类型的值（同`Map`，包括对象、函数等）
- 保持插入顺序（这点与Python显著不同，其Set是无序的），提供`size`属性和丰富方法（`add()`、`has()`、`delete()`、`clear()`）

```jsx
// A Set is an object that contains unique values
const set = new Set();
set.add('one');
set.add('one'); // 'one' isn't added the second time
console.log(set.has('one')); // Prints 'true'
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

## map、filter和reduce

### map

**`map`** 是数组的一个高阶函数，用于对数组中的每个元素执行指定的操作，并返回一个新数组。

**可调用对象**主要是数组，其他的转成数组调用：

- **数组 (Array)** - 最常用
- **类数组对象** - 具有 `length` 属性和索引元素的对象
- **Set** (需要先转换为数组)
- **Map** (需要先转换为数组)
- **字符串** (需要先转换为数组或使用 Array.from)
- **NodeList** (DOM 集合)
- **Arguments** 对象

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

特性：

- 不会修改原数组
- 自动处理稀疏数组
  
    ```jsx
    const sparse = [1, , 3]; // 中间有空位
    const result = sparse.map(x => x * 2); // [2, empty, 6]
    ```
    
- 支持链式调用
  
    ```jsx
    const result = [1, 2, 3, 4, 5]
      .map(x => x * 2)        // [2, 4, 6, 8, 10]
      .filter(x => x > 5)     // [6, 8, 10]
      .map(x => x.toString()); // ['6', '8', '10']
    ```
    

### filter

**`filter`** 用于从集合中筛选出满足条件的元素，返回一个新的集合。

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