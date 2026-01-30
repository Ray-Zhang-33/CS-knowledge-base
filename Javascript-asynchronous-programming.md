# 并发

**同步编程 (Synchronous Programming)**

同步编程模型遵循一个**自上而下 (top-down)** 的执行流程，它保证了**前一个指令**完全执行并完成之后，才会执行下一个指令。

- 程序执行流程：自上而下
- 关键保证：前一个指令保证在执行下一个指令之前完全完成
- 优势：非常容易进行逻辑推理和理解

**异步编程 (Asynchronous Programming)**

异步编程模型允许程序拥有**多个控制流 (multiple flows of control)**，这些控制流通常被称为**线程**(threads)**。**这些线程可以交错执行 (interleave)或同时运行。

- 程序特性：拥有多个控制流（即线程）
- 执行方式：线程可以交错或同时运行
- 劣势/挑战：更难以进行逻辑推理和理解

---

## **两种并发的模型（简要）**

抢占式多任务（Pre-emptive Multitasking）

- 操作系统拥有绝对的控制权，可以根据预定的调度策略，随时中断（或“抢占”）一个正在运行的任务，并将中央处理器（CPU）分配给另一个等待运行的任务
- 其概念包括时间片，内核控制和上下文切换等
- 适合CPU密集型的应用，也就是多数时间都需要CPU进行计算
- 真正的并行：它可以真正的同时运行多个任务，充分利用多核CPU
- 目前的主流操作系统都采用这种方式保证系统的稳定和响应能力

协作式多任务（Cooperative Multitasking）

- 协作式多任务是一种早期的、相对简单的多任务管理方式。
- 运行中的任务（进程或应用程序）拥有对CPU的完全控制权，并且必须“协作”地、自愿地将控制权交还给操作系统，以便其他任务有机会运行
- 适合I/O密集，网络请求密集的任务（相比之下CPU工作时间很短），以及简单，低开销和高开发效率的场景
- 只能实现并发（多个任务交替执行），无法实现真正的并行
- 多用于嵌入式，**Javascript**

# Javascript事件循环

**JavaScript 引擎本身是单线程的，**如果 JavaScript 只能顺序执行所有任务，那么当遇到耗时的操作（比如网络请求、定时器）时，整个程序就会被阻塞，用户界面也会“卡住”，这显然是不可接受的。

为了解决单线程的阻塞问题，JavaScript 引入了**事件循环**机制来实现**非阻塞**的异步编程

---

### 事件循环的组成部分

事件循环机制主要涉及到以下几个核心概念：

**1. 调用栈 (Call Stack) / 主线程**

- 这是 JavaScript 引擎执行代码的地方。
- 同步任务（例如函数调用、简单的计算）会立即进入并在这里执行。
- 当一个函数执行完毕，它会从栈中弹出。

**2. 任务队列 (Task Queues)** 

异步任务在完成其等待时间或条件后，它们的回调函数会被放入不同的任务队列中等待执行。任务队列主要分为两大类：

- 宏任务队列 (Macrotask Queue)：也称为 Task Queue。
    - **常见的宏任务：** 整个 `script` 脚本的执行、`setTimeout()`、`setInterval()`、`setImmediate` (Node.js)、I/O 操作、UI 渲染/交互事件
- 微任务队列 (Microtask Queue)：优先级高于宏任务。
    - **常见的微任务：** `Promise` 的 `.then()`、`.catch()`、`.finally()` 回调、`async/await` 中的 `await` 后面的内容、`queueMicrotask()`、`process.nextTick` (Node.js)

**3. Web API / Node.js API**

- 这些不是 JavaScript 引擎的一部分，而是浏览器（如 `setTimeout`、`DOM` 事件、`XMLHttpRequest`）或 Node.js 环境（如 `fs` 文件操作）提供的接口
- 当主线程遇到异步任务时，它会将这些任务交给对应的 **Web API** 或 **Node.js API** 去处理
    - 如处理计时器，网络通信和事件入队

---

### 事件循环的执行流程（浏览器环境）

事件循环是一个**持续运行**的机制，它的基本执行流程可以概括为以下几步：

1. **执行宏任务**：从宏任务队列中取出**最老**的一个任务（例如，第一次事件循环会先执行整个 `<script>` 脚本）。
2. **执行同步代码**：该宏任务在执行过程中，会执行所有同步代码。
3. **收集异步任务**：
    - 如果遇到 **宏任务**（如 `setTimeout`），将其回调交给 Web API 并等待，完成后进入**宏任务队列**。
    - 如果遇到 **微任务**（如 `Promise.then`），将其回调立即放入**微任务队列**。
4. **执行微任务**：当前宏任务（即整个同步代码块）执行完毕后，调用栈清空。此时，事件循环会**检查微任务队列**。
    - **依次执行**微任务队列中的所有微任务，直到微任务队列清空为止。
5. **渲染**：在微任务执行完毕后，浏览器可能会进行一次 **UI 渲染**（如果 DOM 有变化）。
6. **下一个循环**：渲染完成后，事件循环会进入下一轮，再次从**宏任务队列**中取出下一个任务，重复步骤 1-5。

**简而言之：**

> 一个宏任务 → 所有的微任务 → 渲染 → 下一个宏任务
> 

**事件循环的问题**

- 由于所有事件在单线程循环，所以单个事件由于网络请求或者CPU长时间计算，导致其长时间运行时，会阻塞所有其他任务
- 导致页面失去响应

**解决方法包括：**

- 将所有的网络请求使用异步完成
- CPU密集型的任务推到后端运行

---

### **示例**

```jsx
function textInject(tag, str) {
    // 将字符串添加到DOM
    // ... 
}

function baz() {
    console.log("bye!!!");
    textInject("h3", "baz");
}

function bar() {
    textInject("h2", "bar");
}

// use the event loop to make bar and baz appear at different times
function foo() {
    textInject("h1", "foo");

    setTimeout(baz, 1000);
    console.log("hello!!!");
    setTimeout(bar, 2500);
}

foo();
```

其运行的流程是：

| **步骤** | **队列/堆栈状态** | **执行动作** | **输出/结果** | **任务类型** |
| --- | --- | --- | --- | --- |
| **1** | **主线程：** `foo()` | 调用 `foo()` 函数（作为第一个**宏任务**开始） | - | 宏任务 |
| **2** | **主线程：** `foo()` | 执行 `textInject("h1", "foo")` | `Injecting <h1, foo>` | 同步 |
| **3** | **Web API** | 遇到 `setTimeout(baz, 1000)`，交给 Web API 计时。 | - | 异步 (宏任务) |
| **4** | **主线程：** `foo()` | 执行 `console.log("hello!!!")` | **hello!!!** | 同步 |
| **5** | **Web API** | 遇到 `setTimeout(bar, 2500)`，交给 Web API 计时。 | - | 异步 (宏任务) |
| **6** | **主线程** | `foo()` 执行完毕，主线程（调用栈）清空。 | - | - |
| **7** | **事件循环** | **主线程空闲**。事件循环检查队列。 | - | - |
| **8** | **宏任务队列** | 等待 1000ms 后，`baz` 函数进入宏任务队列。 | - | 宏任务 |
| **9** | **事件循环** | 1000ms 后，事件循环取出并执行**第二个宏任务**：`baz()`。 | - | 宏任务 |
| **10** | **主线程：** `baz()` | 执行 `console.log("bye!!!")` | **bye!!!** | 同步 |
| **11** | **主线程：** `baz()` | 执行 `textInject("h3", "baz")` | `Injecting <h3, baz>` | 同步 |
| **12** | **主线程** | `baz()` 执行完毕，调用栈清空。 | - | - |
| **13** | **宏任务队列** | 等待 2500ms 后，`bar` 函数进入宏任务队列。 | - | 宏任务 |
| **14** | **事件循环** | 2500ms 后，事件循环取出并执行**第三个宏任务**：`bar()`。 | - | 宏任务 |
| **15** | **主线程：** `bar()` | 执行 `textInject("h2", "bar")` | `Injecting <h2, bar>` | 同步 |
| **16** | **主线程** | `bar()` 执行完毕，所有任务完成。 | - | - |

# XMLHttpRequest

XMLHttpRequest最初是由微软在Internet Explorer 5 中于 1999 年以 ActiveX 对象的形式实现的，用于 Outlook Web Access。后来，其他浏览器（如 Mozilla、Safari）也模仿并实现了这个对象，使其成为事实标准，最终被 W3C 标准化。

- 是**浏览器提供的一个内置 API，**可以直接在Javascript中使用
    - 允许网页在不刷新整个页面的情况下，与服务器进行异步通信，从服务器获取数据或向服务器发送数据
- 是现代 Web 开发中 **Ajax**（Asynchronous JavaScript and XML）技术的核心组件和基石
- 它早在Ajax标准被提出之前就已经存在了
- 用于在客户端和服务器之间传输数据。早期的数据格式是XML，但它现在常用于传输各种类型的数据，尤其是 **JSON**

最小代码示例：

```jsx
// Create a new potential XML HTTP request
const xhr = new XMLHttpRequest();

// Initialise the request with the HTTP verb and URL
xhr.open("GET", "https://developer.mozilla.org/en-US/docs/Web/API/XMLHttpRequest");

// An event handler to run when the request has received its response
xhr.onload = (ev : ProgressEvent) => {
    // xhr.status contains the HTTP status code
    if (xhr.status === 200) {
        // xhr.statusText is a DOM string indicating the result. For 200, it will be "Ok"
        console.log(xhr.statusText);
    } else {
        console.error("Response didn't complete successfully :(");
    }
}

// Sometimes a request will fail to even send. This will throw an exception we need to catch
try {
    xhr.send();
} catch (e) {
    console.error("Unable to send request: " + e);
}
```

### XHR 的标准流程

总之，XHR 的流程是：**创建 → 配置 → 设置监听 → 发送**。

**1. 创建 XHR 对象**

```jsx
const xhr = new XMLHttpRequest();

```

**2. 配置请求**

使用 `open()` 方法配置请求的基本信息：

- 请求方法（GET、POST 等）
- 请求的 URL
- 是否异步（通常为 `true`）

```jsx
xhr.open('GET', '/api/data', true);
```

**3. （可选）设置请求头**

对于 POST 或 PUT 等请求，可能需要设置请求头，例如指定内容类型：

```jsx
xhr.setRequestHeader('Content-Type', 'application/json');
```

**4. 注册事件监听器**

主要监听 `onload` 和 `onerror` 事件：

- `onload`：请求成功完成时触发
- `onerror`：网络错误或请求失败时触发
- `onreadystatechange`：状态改变时触发（传统方式，现已较少使用）

```jsx
xhr.onload = function() {
  if (xhr.status >= 200 && xhr.status < 300) {
    // 请求成功
    console.log(xhr.responseText); // 响应文本
    // 通常需要解析 JSON
    const data = JSON.parse(xhr.responseText);
    console.log(data);
  } else {
    // HTTP 错误
    console.error('请求失败，状态码：', xhr.status);
  }
};

xhr.onerror = function() {
  // 网络错误
  console.error('网络错误，请求失败');
};

```

**5. 发送请求**

使用 `send()` 方法发送请求。对于 GET 请求，通常传入 `null` 或不传参数；对于 POST 请求，传入请求体数据。

```jsx
// GET 请求
xhr.send();

// POST 请求
xhr.send(JSON.stringify({ name: '张三', age: 25 }));
```

---

### 注意事项

- XHR 默认是异步的，避免阻塞页面。
- 响应数据在 `xhr.responseText` 中，通常需要手动解析 JSON。
- 现代开发中推荐使用 `fetch()` 或 `axios` 等更现代的工具，它们基于 Promise，语法更简洁。

### 回调地狱（callback hell)

一般的异步操作由于读取文件或网络请求完成速度不同，即使按顺序发起异步操作，其完成顺序仍然是随机的（即不一定按发起的顺序完成）。为了使其维持一定顺序，会出现回调函数层层嵌套的情况导致：

- **可读性差** - 代码呈现"金字塔"形状，难以理解逻辑流程
- **维护困难** - 修改或调试时容易出错
- **错误处理复杂** - 每层都需要单独处理错误
- **代码复用性低**

```jsx
getData(function(a) {
    getMoreData(a, function(b) {
        getMoreData(b, function(c) {
            getMoreData(c, function(d) {
                getMoreData(d, function(e) {
                    // 终于得到最终结果
                    console.log(e);
                });
            });
        });
    });
});
```

**现代的解决方案是：**

- **Promise** - 链式调用代替嵌套
- **Async/Await** - 用同步的写法处理异步操作
- **模块化函数** - 将回调提取为独立的命名函数

# Promise

Promise是：

- 未来值的代理对象
- 异步执行
- 支持链式调用、分支和错误处理

它具有四种状态：

1. **Pending（待定）** - 尚未完成评估
2. **Fulfilled（已兑现）** - 成功完成评估
3. **Rejected（已拒绝）** - 评估失败
4. **Settled（已敲定）** - 已拒绝或已兑现（终态）

### 构造函数

```jsx
new Promise((resolve, reject) => {
  *// 异步操作*
  if (成功) {
    resolve(value);  *// 调用 resolve() 表示成功*
  } else {
    reject(error);   *// 调用 reject() 表示失败*
  }
});
```

### .then() 方法

- **最常见的链式调用方式**
- **前一个 Promise fulfilled 时执行下一个操作**

```jsx
promise.then(result => {
  *// 处理成功结果*
});
```

### .catch() 方法

- **统一的错误处理器**
- **捕获链中所有上游的错误/拒绝**

```jsx
promise.catch(error => {
  *// 处理错误*
});
```
```

### 链式调用（Chaining）

1. **嵌套执行依赖操作**
    - 每个 `.then()` 只在前一个 Promise fulfilled 时运行
    - 形成顺序执行的操作链
2. **错误传递**
    - 任何错误/拒绝会传递到最近的 `.catch()`
    - 错误会跳过中间的 `.then()` 直到遇到 `.catch()`
3. **错误后继续**
    - `.catch()` 之后可以继续执行更多操作
    - 错误被处理后，链条可以恢复正常执行
4. **返回新 Promise**
    - 每个 `.then()` 都返回一个包装前一个 Promise 的新 Promise
    - 即使回调不返回 Promise 也是如此（会自动包装返回值）
5. **存储结构 vs 执行顺序**
    - **存储结构**：像俄罗斯套娃一样层层嵌套
    - **执行顺序**：像栈一样，最内层的先执行

```jsx
startToPrepareDinner()
  .then(() => lightBBQ())
  .then(() => cookSteak())
  .then(() => startMusic())
  .then(() => watchSunset())
  .then(() => reflect())
  .catch(error => handleError(error));
```

/* 执行顺序：
startToPrepareDinner 
    ↓ (成功后)
lightBBQ 
    ↓ (成功后)
cookSteak 
    ↓ (成功后)
startMusic 
    ↓ (成功后)
watchSunset 
    ↓ (成功后)
reflect
    ↓ (任何步骤出错)
handleError
*/
```

### 分支（Branching）

- 在同一个 Promise 上调用多个 `.then()` = 分支
- 当父 Promise resolved 时，所有 `.then()` 按顺序调用
- 允许在 fulfillment 时实现复杂的控制流

```jsx
const promise = fetchData();
promise.then(data => console.log(data));
promise.then(data => saveToCache(data));
promise.then(data => updateUI(data));
```

### 错误处理机制

- **错误/异常总是导致拒绝**
- **显式拒绝**：通过调用 `reject()` 完成
- **隐式拒绝**：任何异常都会导致隐式拒绝
- **错误传递**：`.catch()` 可以处理错误或通过重新抛出传递到下一个 `.catch()`
- **finally()**：无论是否发生错误都会运行

注意try .. catch… 不适用于promise的错误处理

---

### Promise 编排

| 方法 | 说明 | 使用场景 |
| --- | --- | --- |
| `Promise.all()` | 所有 Promise 都 resolve 时才 resolve<br>任何一个 reject 则立即 reject | 需要等待所有异步操作完成 |
| `Promise.allSettled()` | 所有 Promise 都 settled（无论成功失败）后 resolve<br>返回每个 Promise 的状态和结果 | 需要知道所有操作的结果，无论成功失败 |
| `Promise.any()` | 至少一个 Promise resolve 时就 resolve<br>所有都 reject 才 reject | 只需要一个成功结果即可 |
| `Promise.race()` | 第一个 settled 的 Promise 决定结果。无论是 resolve 还是 reject | 需要最快的响应，或设置超时 |
| `Promise.reject()` | 立即返回一个带值的 rejected Promise | 快速创建失败的 Promise |
| `Promise.resolve()` | 立即返回一个带值的 resolved Promise | 快速创建成功的 Promise 或包装值 |

### 类 Promise 对象（Thenables）

**什么是 Thenable？**

- **定义**：任何具有 `then()` 方法的对象或类都被视为"类 Promise"或"thenable"
- **兼容性**：可以与 Promise 链式调用一起使用
- **用途**：对自定义类型的链式调用提供细粒度控制

```jsx
*// 创建一个 thenable 对象*
const thenable = {
  then(resolve, reject) {
    setTimeout(() => resolve('完成'), 1000);
  }
};

*// 可以像 Promise 一样使用*
Promise.resolve(thenable)
  .then(result => console.log(result));  *// 1秒后输出: "完成"// 自定义 thenable 类*
class CustomThenable {
  constructor(value) {
    this.value = value;
  }
  
  then(resolve, reject) {
    *// 自定义逻辑*
    if (this.value > 0) {
      resolve(this.value * 2);
    } else {
      reject('值必须大于0');
    }
  }
}

*// 使用自定义 thenable*
const custom = new CustomThenable(5);
Promise.resolve(custom)
  .then(result => console.log(result))  *// 输出: 10*
  .catch(error => console.log(error));
```

# Fetch

基于Promise的现代Ajax技术，是XMR的现代化、更灵活更强大的替代品

## 主要特点

1. **Promise 机制**
    - 只要收到响应（Response），Promise 就会 resolve，即使 HTTP 状态码不是 200
    - 只有在网络错误时才会 reject
    - 通过链式调用 `.then()` 来访问请求结果
2. **可配置选项**
    - fetch() 的第二个参数（可选）可以控制请求选项，例如：
        - 身份验证（Authentication）
        - 跨域资源共享（CORS）
        - HTTP 方法（GET、POST、PUT、DELETE 等）

fetch属于微任务，在微任务队列排队

## 执行流程简述

1. javascript同步代码执行到fetch的时候，立刻发起网络请求
    1. JavaScript只负责执行 JS 代码，请求委托被交给浏览器的网络线程API
    2. 浏览器对多个 `fetch()` 调用会**并行**发起多个网络请求
    3. 网络通信由**浏览器底层**(操作系统的网络栈)处理，**不占用 JavaScript 主线程**
2. javascript会依照事件循环的顺序继续执行代码操作
    1. 此时当执行到.then回调的时候，网络通信不一定完成
    2. 在同步代码执行完，Call Stack 清空后，事件循环会检查微任务队列
3. 当网络通信最终完成后，相应的 promise 回调会被放入微任务队列等待下次事件循环时执行
    1. 如果此时网络未完成时：promise 仍是 pending；微任务队列为空；继续等待...

## **fetch请求示例**

```jsx
// 示例 1: 基本 GET 请求
fetch('https://api.example.com/users')
  .then(response => {
    // 检查响应状态
    if (!response.ok) {
      throw new Error(`HTTP error! status: ${response.status}`);
    }
    return response.json();
  })
  .then(data => {
    console.log('用户数据:', data);
  })
  .catch(error => {
    console.error('请求失败:', error);
  });

// 示例 2: 带配置选项的 POST 请求
fetch('https://api.example.com/login', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
    'Authorization': 'Bearer your-token-here'
  },
  mode: 'cors', // CORS 设置
  body: JSON.stringify({
    username: 'user123',
    password: 'password123'
  })
})
  .then(response => response.json())
  .then(data => {
    console.log('登录成功:', data);
  })
  .catch(error => {
    console.error('登录失败:', error);
  });

// 示例 3: 使用 async/await（更现代的写法）
async function fetchUserData() {
  try {
    const response = await fetch('https://api.example.com/users/1');
    
    if (!response.ok) {
      throw new Error(`HTTP error! status: ${response.status}`);
    }
    
    const data = await response.json();
    console.log('用户信息:', data);
    return data;
  } catch (error) {
    console.error('获取数据失败:', error);
  }
}

fetchUserData();
```

## 分阶段处理响应对象

- fetch() 返回一个 Response 对象。检查状态码（response.ok 或 response.status），然后解析响应体（如 json()、text（））
- fetch() 仅在网络错误时抛出异常，不会因 HTTP 错误（如 404）而失败，因此需手动检查。
- 响应体是流式数据，只能读取一次。如果需要多次读取，使用 response.clone()

### **第一个 .then：处理 HTTP 响应对象**

```jsx
fetch('/api/user')
  .then(response => {
    console.log(response);
    // Response {
    //   ok: true,
    //   status: 200,
    //   statusText: "OK",
    //   headers: Headers {},
    //   body: ReadableStream,  ← 注意这里！
    //   ...
    // }
    
    return response.json();  // 返回一个新的 Promise
  })
```

**接收到的是 `Response` 对象**，它包含：

- HTTP 状态码 (status)
- 响应头 (headers)
- **响应体的流 (body)** - 这是关键，是一个**流对象** (ReadableStream)，里面包含的是**原始的二进制数据。**
    - 可以选择多种读取方式
      
        ```jsx
         // 1. JSON 数据
        	response.json();
          // body (字节) → UTF-8 解码 → JSON 解析 → JS 对象
            
          // 2. 纯文本
          const text = await response.text();
          // body (字节) → UTF-8 解码 → 字符串
          
          // 3. 二进制文件（图片、PDF 等）
          const blob = await response.blob();
          // body (字节) → Blob 对象
          
          // 4. 原始二进制数据
          const buffer = await response.arrayBuffer();
          // body (字节) → ArrayBuffer
          
          // 5. 直接操作流（高级用法）
          const reader = response.body.getReader();
        ```
        

注意此阶段**响应体数据可能还没完全下载完**

### **第二个 .then：处理解析后的数据**

- 对解析后的数据进行操作，如渲染到页面、存储到变量或进一步处理
- 处理实际的业务逻辑

# Async/Await

**Async/Await** 是现代 JavaScript（ES2017+）中处理异步操作的语法糖，它让异步代码看起来像同步代码一样清晰易读。

### async 函数

- 在函数前加上 `async` 关键字，该函数会自动返回一个 Promise
- 即使返回普通值，也会被包装成 resolved 的 Promise

```jsx
async function example() {
    return "Hello";  *// 等同于 return Promise.resolve("Hello")*
}
```

### await 关键字

- 只能在 `async` 函数内使用
- 暂停函数执行，等待 Promise 完成
- 返回 Promise 的结果值

示例：

```jsx
// Promise 链式调用（较难阅读）
function fetchUserData() {
    fetch('https://api.example.com/user')
        .then(response => response.json())
        .then(user => {
            return fetch(`https://api.example.com/posts/${user.id}`);
        })
        .then(response => response.json())
        .then(posts => {
            console.log(posts);
        })
        .catch(error => console.error(error));
}

// Async/Await 写法（清晰直观）
async function fetchUserData() {
    try {
        const response = await fetch('https://api.example.com/user');
        const user = await response.json();
        
        const postsResponse = await fetch(`https://api.example.com/posts/${user.id}`);
        const posts = await postsResponse.json();
        
        console.log(posts);
    } catch (error) {
        console.error(error);
    }
}
```

### 错误处理

使用 `try...catch` 来捕获错误：

```jsx
async function getData() {
    try {
        const result = await someAsyncOperation();
        return result;
    } catch (error) {
        console.error('出错了:', error);
        *// 可以重新抛出或返回默认值*
        throw error;
    }
}
```