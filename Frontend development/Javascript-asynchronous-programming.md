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

JavaScript 引擎本身是单线程的，这意味着 JavaScript 只能在单个时间点执行一项操作。那么当遇到耗时的操作（比如网络请求、定时器）时，整个程序就会被阻塞，用户界面也会“卡住”，这显然是不可接受的。

为了解决单线程的阻塞问题，JavaScript 引入了**事件循环**机制来实现**非阻塞**的异步编程

---

### 事件循环的组成部分

事件循环机制主要涉及到以下几个核心概念：

**1. 调用栈 (Call Stack) / 主线程**

- 这是 Javascript 引擎执行代码的地方。
- 同步任务（例如函数调用、简单的计算）会立即进入并在这里执行。
- 当一个函数执行完毕，它会从栈中弹出。

**2. 任务队列 (Task Queues)** 

异步任务在完成其等待时间或条件后，它们的回调函数会被放入不同的任务队列中等待执行。任务队列主要分为两大类：

- 宏任务队列 (Macrotask Queue)：也称为 Task Queue。
    - **常见的宏任务：** 整个 `script` 脚本的执行、`setTimeout()`、`setInterval()`、`setImmediate` (Node.js)、I/O 操作、UI 渲染/交互事件。
    - 有些资料也称为回调队列（callback queue），强调的是它的功能：存放回调函数。
- 微任务队列 (Microtask Queue)：优先级高于宏任务。
    - **常见的微任务：** `Promise` 的 `.then()`、`.catch()`、`.finally()` 回调、`async/await` 中的 `await` 后面的内容、`queueMicrotask()`、`process.nextTick` (Node.js)

**3. Web API / Node.js API**

- 这些不是 JavaScript 引擎的一部分，而是浏览器（如 `setTimeout`、`DOM` 事件、`XMLHttpRequest`）或 Node.js 环境（如 `fs` 文件操作）提供的接口
- 当主线程遇到异步任务时，它会将这些任务交给对应的 **Web API** 或 **Node.js API** 去处理
    - 如处理计时器，网络通信和事件入队

---

### 事件循环的执行流程（浏览器环境）

事件循环是一个**持续运行**的机制，它的基本执行流程可以概括为以下几步：

1. **执行宏任务**：从宏任务队列中取出**最老**的一个任务。
2. **执行同步代码**：该宏任务在执行过程中，会执行所有同步代码。
3. **收集异步任务**：
    - 如果遇到 **宏任务**（如 `setTimeout`），将其回调交给 Web API 并等待，完成后进入**宏任务队列**。
    - 如果遇到 **微任务**（如 `Promise.then`），将其回调立即放入**微任务队列**。
4. **执行微任务**：当前宏任务（即整个同步代码块）执行完毕后，调用栈（Call Stack）清空。此时事件循环会**检查微任务队列**，依次执行微任务队列中的所有微任务，**直到微任务队列清空为止**。
5. **渲染**：浏览器通常会在一个 task 执行完成，且该 task 产生的 microtasks 全部清空之后，也就是主线程空闲时进行渲染。渲染可能会被长时间的宏任务或者多个微任务阻塞。
6. **下一个循环**：渲染完成后，事件循环会进入下一轮，再次从**宏任务队列**中取出下一个任务，重复步骤 1-5。

简而言之：

> 每完成一个宏任务 →就执行微任务队列直到其清空 → 渲染 → 下一个宏任务
> 



**执行一个JS script的完整事件循环**

1. 整个脚本文件（`<script>` 标签内的代码或模块文件）本身被视为一个整体，当作**第一个宏任务**放入宏观队列。（视具体实现细节，或由主线程直接开始执行，但在事件循环模型中它等价于一个宏任务）。
2. 事件循环从宏观队列中取出这个“脚本宏任务”，将其推入**调用栈（Call Stack）**。
3. 调用栈开始**逐行执行**其中的同步代码。
   - 遇到同步语句（如 `console.log`, 变量赋值，函数调用）：直接在调用栈中执行。
   - 遇到异步 API（如 `setTimeout`, `Promise`）：
     - 如果是 `setTimeout`：浏览器/Node 的 Web APIs/Node APIs 部分会注册定时器，**回调函数**会在未来被推入**宏观队列**。
     - 如果是 `Promise.then`：**回调函数**会被推入**微任务队列**。
4. **执行完毕出栈**：当这个脚本中的所有**同步代码**执行完毕后，整个脚本任务从调用栈中弹出（Call Stack 变空）。
5. **检查微任务**：此时，事件循环会检查**微任务队列**。如果有微任务（比如刚才注册的 `Promise.then`），会将它们依次推入调用栈执行，直到微任务队列清空。
6. **渲染（可选）**：如果需要 UI 更新，浏览器可能会在此处进行渲染。
7. **下一个宏任务**：微任务清空后，事件循环才会回到宏观队列，取出**下一个**宏任务（比如 `setTimeout` 的回调）重复上述过程。

**事件循环的问题**

- 由于所有事件在单线程循环，所以单个事件由于网络请求或者CPU长时间计算，导致其长时间运行时，会阻塞所有其他任务导致页面失去响应

**解决方法包括：**

- 将所有的网络请求使用异步完成
- CPU密集型的任务推到后端运行

---

### 事件循环**示例**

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

1. 在call stack执行 Script Task，调用`foo()`函数
   1. （同步代码）执行`textInject("h1", "foo");`，此时DOM被修改，但还没有被绘制到屏幕
   2. （同步代码）执行`setTimeout(baz, 1000);`，注册timer并交给Web API计时，此时不会把回调函数`baz`放入任务队列。
   3. （同步代码）执行` console.log("hello!!!");`，立刻在控制台输出文字。
   4. （同步代码）执行`setTimeout(bar, 2500);`，注册timer并交给Web API计时，此时不会把回调函数`bar`放入任务队列。至此全部是同步代码，两个计时器几乎同时开始时间。
   5. `foo()`执行完毕，call stack清空。
2. 此时call stack、宏和微任务队列全部是空的，等待计时器计时。浏览器此时可能执行一次渲染。
3. 1秒后，第一个setTimeout的计时器到期，`baz`被放入宏任务队列。
4. 事件循环发现call stack是空的，于是将baz取出并放入call stack。
5. 在call stack执行`baz()`
   1. （同步代码）执行` console.log("bye!!!");`，立刻在控制台输出文字。
   2. （同步代码）执行`textInject("h3","baz");`，同步修改DOM，未开始渲染。
   3. `baz()`执行完毕，call stack再次清空。
6. call stack、宏和微任务队列再次全部为空，等待计时器，浏览器可能进行渲染。
7. 2秒后，第二个计时器到期，`bar`被放入宏任务队列。注意这个到期的计时是从调用`setTimeout(bar, 2500);`是就开始的，而非按执行顺序第6步之后才开始计时。
8. 事件循环将`bar`取出并放入到call stack。
9. 在call stack执行`bar()`
   1. （同步代码）执行`textInject("h2","bar");`，同步修改DOM，未开始渲染。
   2. `bar()`执行完毕，call stack再次清空。
10. call stack、宏和微任务队列全部为空，浏览器可能进行一次渲染。



# Promise

Promise是未来才会结束的事件的代理对象(Proxy)，可以理解为异步操作在同步代码中的的接口。

Promise既是一个对象，又是一个构造函数。它由社区最早提出和实现，ES6 将其写进了语言标准，原生提供`Promise`对象即统一的 API，各种异步操作都可以用同样的方法进行处理。

### 构造函数

```javascript
var promiseExample = new Promise((resolve, reject) => {
  // 同步操作
  if (成功) {
    resolve(value);  // 调用 resolve()也是同步操作，表示成功。将状态改为 fulfilled
  } else {
    reject(new Error());   // 调用 reject() 也是同步操作，表示失败。将状态改为 rejected
  }
});
```

`Promise` 构造函数接收一个执行器函数，该函数由 JavaScript 引擎立即同步执行，并传入两个参数：`resolve` 和 `reject`。这两个函数由引擎提供，用于控制 Promise 的状态流转：

- **`resolve(value)`**：
  - **动作**：如果 Promise 当前状态仍是 `pending`，则将其状态立即更改为 **`fulfilled`**（已成功）。
  - **传值**：将传入的 `value` 保存为该 Promise 的结果值。
  - **调度**：立即将所有已注册的 `.then()` 成功回调函数放入**微任务队列**中，等待当前同步代码执行完毕后依次执行，并将 `value` 作为参数传递给这些回调。
  - 此操作可以是同步发生，不依赖于外部异步操作。
- **`reject(reason)`**：
  - **动作**：如果 Promise 当前状态仍是 `pending`，则将其状态立即更改为 **`rejected`**（已失败）。
  - **传值**：将传入的 `reason`（通常是 Error 对象）保存为该 Promise 的失败原因。
  - **调度**：立即将所有已注册的 `.then()` 失败回调函数（或 `.catch()` 回调）放入**微任务队列**中，等待执行，并将 `reason` 作为参数传递。

### 状态

Promise对象的状态不受外界影响，只有异步操作的结果，可以决定当前是哪一种状态。一旦状态改变，就不会再变。

它具有三种状态：

1. **Pending（待定）** - 尚未完成评估
2. **Fulfilled（已兑现）** - 成功完成评估
3. **Rejected（已拒绝）** - 评估失败

**Settled（已敲定）**一个逻辑术语，非独立的状态。描述promise已拒绝或已兑现（终态）。



## 处理方法

### `.then()`

处理成功。`.then()` 方法接受一个回调函数，这个函数的参数就是你在构造函数中通过 `resolve(value)` 传出的那个 `value`。

```javascript
myPromise.then((value) => {
  console.log("成功拿到了数据：", value);
});
```

### `.catch()`

处理失败。当异步操作出错（调用了 `reject`）时，`.catch()` 里的回调函数就会被执行。它接收 `reject(error)` 传出的错误对象。

```javascript
myPromise.catch((error) => {
  console.error("出错了：", error.message);
});
```

catch会**捕获链中所有上游的错误/拒绝**。所以在.then()中主动抛出错误，也会被catch捕获。

```javascript
const promise = Promise.resolve("第一步成功"); // 快速创建一个成功的 Promise

promise
  .then((data) => {
    console.log(data);
    throw new Error("第二步出错了！"); // 在 then 里面主动抛错
  })
  .catch((err) => {
    console.log("捕获到错误：", err.message);
  });
```

### `.finally()`

始终执行。无论状态是成功还是失败，`.finally()` 都会执行。它通常用于关闭加载动画、断开数据库连接等操作。它**不接受任何参数**，因为它不关心具体的结果是什么。



### 链式调用（Chaining）

1. **嵌套执行依赖操作**
    - 每个 `.then()` 只在前一个 Promise fulfilled 时运行
    - 形成顺序执行的操作链
2. **错误传递**
    - 任何错误/拒绝会传递到最近的 `.catch()`
    - 错误会跳过中间的 `.then()` 直到遇到 `.catch()`
3. **错误后继续**
    - `.catch()` 处理之后之后，链条可以恢复正常执行，继续执行后续的`.then`。
    - catch中的return语句返回的值会被接下来的.then捕获
4. **返回新 Promise**
    - 每个 `.then()` 都返回一个包装前一个 Promise 的新 Promise
    - 即使回调不返回 Promise 也是如此（会自动包装返回值）
5. **存储结构 vs 执行顺序**
    - **存储结构**：像俄罗斯套娃一样层层嵌套
    - **执行顺序**：像栈一样，最内层的先执行

示例

```javascript
startToPrepareDinner()
  .then(() => lightBBQ())
  .then(() => cookSteak())
  .then(() => startMusic())
  .then(() => watchSunset())
  .then(() => reflect())
  .catch(error => handleError(error));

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



### Promise 编排

| 方法 | 说明 | 使用场景 |
| --- | --- | --- |
| `Promise.all()` | 所有 Promise 都 resolve 时才 resolve，任何一个 reject 则立即 reject | 需要等待所有异步操作完成 |
| `Promise.allSettled()` | 所有 Promise 都 settled（无论成功失败）后 resolve，返回每个 Promise 的状态和结果 | 需要知道所有操作的结果，无论成功失败 |
| `Promise.any()` | 至少一个 Promise resolve 时就 resolve，所有都 reject 才 reject | 只需要一个成功结果即可 |
| `Promise.race()` | 第一个 settled 的 Promise 决定结果。无论是 resolve 还是 reject | 需要最快的响应，或设置超时 |
| `Promise.reject()` | 立即返回一个带值的 rejected Promise | 快速创建失败的 Promise |
| `Promise.resolve()` | 立即返回一个带值的 resolved Promise | 快速创建成功的 Promise 或包装值 |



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
- 同上文描述，如果await后的表达式不是一个promise，JS 引擎会立即通过 `Promise.resolve()` 把它包装成一个已 resolved 的 Promise。
- **执行行为**：
  - **暂停和挂起**：当执行到 `await` 时，当前 `async` 函数的执行会**暂停**（挂起），并将控制权交还给事件循环，**不阻塞主线程**。
  - **注册回调（同步）**：JS 引擎**立即**在该 Promise 上注册一个隐式的回调函数（等同于 `.then()`）。这个回调的作用是：当 Promise 结算后，将函数的恢复逻辑调度到微任务队列。
  - **等待 Promise**：当 Promise 变为 settled 状态时，上述注册的回调被触发，它将 `async` 函数的**恢复执行逻辑**（其实就是后续代码）作为一个**微任务**放入微任务队列。
  - **继续执行**：在当前宏任务执行完毕，开始执行微任务队列。执行该微任务时，`async` 函数会从 `await` 处**恢复执行**，并将 Promise 的结果（或抛出的错误）返回给 `await` 表达式，接着执行后续代码。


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

实际上，await后的代码就是原来包在`.then()`内部的代码，引擎在底层处理await时也会将其转换为类似`.then()`的结构。如果有多个 `await`，就相当于**链式调用（Chaining）**多个 `.then()`。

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

需要注意的是， await 语法并非一定要配合`try catch`使用。

当被 await 的 promise reject 时，它同原生promise一样会在 async 函数里同步地 throw error。如果需要在此代码层级（如service层）处理这个错误，就加上catch；如果不在这一层处理则不要加try catch，错误会自动沿着调用链往上冒，由更上层的调用者处理。



Last updated: 04/08/2026