# 客户端-服务器模型

现实的网络应用由客户端、服务器构成，两者通过请求、回应网络通信传递内容

## 两者关注的核心问题：延迟与吞吐量

- 客户端
  - 低延迟最为重要 ： 交互性 + 响应速度
  - 页面加载越快越好，最好只加载一次
  - 因刷新页面导致的丢失浏览位置，是糟糕的用户体验
- 服务端
  - 最大化吞吐量最为重要
  - 需要至少处理数千个请求
  - 资源（时间、能耗、服务器数量）成本高昂

## 客户端-服务器简要发展历程

- 1990年代至2000年代初
  - 客户端：绝大多数为桌面浏览器
  - 服务器：部署在本地现场
  - 特征：“静态网页”时代，即采用服务端渲染（SSR）
  - 扩展方式：通过升级单台服务器性能来实现纵向扩展
- 2000年代中期至2010年代初期
  - 客户端：仍以桌面浏览器为主
  - 技术发展：JavaScript 在客户端增加了大量交互功能
  - 扩展方式：仍然主要通过纵向升级服务器来扩展
- 2010年代至今
  - 智能手机时代开启（由 iPhone 引领）
  - 客户端：扩展至物联网（IoT）设备和移动设备
  - 渲染方式：几乎全部转向客户端渲染
  - 服务器部署：以云服务器托管为主流
  - 扩展方式：采用横向扩展，即增加服务器数量来提升系统容量

## 目前的解决方案

**客户端：**

- 将页面呈现（展示层）完全交由前端负责（现在更流行的是混合方案）
- 初始页面加载时仅包含最必要的数据
- 根据需要异步获取数据（即“懒加载”）

**服务端：**

- 通过异步事件处理机制，扩展至每秒处理数百万请求
- 在等待 I/O 操作（如数据库读写、网络请求）时，立即处理其他请求，确保服务器永不空闲
- 通过增加更多服务器，提升负载均衡能力，实现水平扩展



# AJAX

**Ajax**（Asynchronous JavaScript and XML）是一组用于构建**异步 Web 应用**的技术集合，并非单一技术。其核心目的是在不重新加载整个页面的情况下，与服务器进行数据交换并局部更新网页内容，从而实现更流畅的用户体验。

### **核心特点**

- **异步通信**：网页可以在后台与服务器交换数据，用户无需等待页面刷新，操作更流畅。
- **提升用户体验**：实现动态内容加载、实时搜索建议、表单验证等，显著增强交互性和响应速度。
- **前后端解耦**：前端可独立请求所需数据，后端专注于提供数据接口，便于模块化开发和维护。
- **支持离线应用**：结合本地存储等技术，可在网络中断时暂存数据，恢复后同步。

### **技术组成**

Ajax 并非单一技术，而是多种技术的结合：

- 使用 **JavaScript** 发起异步请求
- 通过 **XMLHttpRequest**（或现代的 `fetch` API）与服务器通信
- 数据格式最初以 **XML** 为主，但如今**普遍使用 JSON**，因其更轻量、易解析
- 利用 **DOM** 动态更新页面内容

虽然 “AJAX” 中的 “X” 代表 XML，但如今实际开发中**JSON 已取代 XML 成为主流数据格式**。因此有人戏称应改名为 “**AJAJ**”（Asynchronous JavaScript and JSON），只是这个叫法不如 “AJAX” 顺口，未能流行起来。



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



# Fetch

现代Ajax技术，是浏览器提供的API，用于发起http请求。基于Promise的XMR的现代化、更灵活更强大的替代方案。

## 主要特点

1. **Promise 机制**
   - 只要收到响应，Promise 就会 resolve，即使 HTTP 状态码不是 200
   - 只有在网络错误时才会 reject
   - 通过链式调用 `.then()` 来访问请求结果
2. **可配置选项**
   - fetch() 的第二个参数（可选）可以控制请求选项，例如：
     - HTTP 方法（GET、POST、PUT、DELETE 等）
     - 身份验证（Authentication）
     - 跨域资源共享（CORS）

fetch属于**微任务**，在微任务队列排队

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

## response对象

- fetch() 返回一个 Response 对象。检查状态码（response.ok 或 response.status），然后解析响应体。
- fetch() 仅在网络错误时抛出异常，不会因 HTTP 错误（如 404）而失败，因此需手动检查。
- response对象是流式数据，只能读取一次。如果需要多次读取，使用 response.clone()



**第一个 .then：处理 HTTP 响应对象**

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

- **响应体的流 (body)** - 是一个**流对象** (ReadableStream)，里面包含的是**原始的二进制数据。**
  - 注意此阶段**响应体数据可能还没完全下载完**。
  



**第二个 .then：处理解析后的数据**

可以选择多种读取方式

```jsx
// 只能读取一次，方法本身是异步 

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

- 对解析后的数据进行操作，如渲染到页面、存储到变量或进一步处理
- 处理实际的业务逻辑



## 取消请求

使用浏览器提供的 AbortController  API。`AbortController` 就像是一个“遥控器”，而它关联的 `AbortSignal` 则是“接收器”。

**流程**：

1. **实例化**：创建一个控制器的实例。
2. **绑定**：将控制器的 `signal` 传递给 `fetch` 的配置项。
3. **触发**：调用控制器的 `abort()` 方法，此时 `fetch` 的 Promise 会立即被拒绝（Reject）。

```javascript
// 1. 创建控制器
const controller = new AbortController();
const signal = controller.signal;

// 2. 发起请求并绑定 signal
fetch('https://api.example.com/data', { signal })
  .then(response => response.json())
  .then(data => console.log(data))
  .catch(err => {
    // 3. 处理取消后的逻辑
    if (err.name === 'AbortError') {
      console.log('请求已被用户手动取消');
    } else {
      console.error('其他错误:', err);
    }
  });

// 4. 在需要的时候取消请求（例如 500ms 后）
setTimeout(() => controller.abort(), 500);
```

使用场景：

- React组件卸载，防止数据竞态
- 搜索框防抖
- 超时控制



# DOM

Document Object Model，文档对象模型，是一个跨平台且独立于语言的 API。将HTML或XML文档视为树状结构，其中每个节点都是一个代表文档一部分的对象。

DOM 用逻辑树来表示文档。树的每个分支都以一个节点结尾，每个节点都包含对象。

**DOM数据类型**

- Document
    - The type of the document object. Represents the root of the entire DOM.
- Element
    - A node in the DOM tree. Objects of this type implement an interface that allows interacting with the document.
- NodeList
    - An array of elements, like the kind that is returned by the method.

### 读取DOM元素

```jsx
// 1
// Returns an html element with the given id
document.getElementById(id);

// Returns a DOM HTMLCollection of all matches
document.getElementsByTagName(name);
document.getElementsByClassName(classname);

//2
// Returns the first Element that matches the selector
document.querySelector(query);

// 查找全部匹配元素
document.querySelectorAll(query);

// 在元素上调用
sidebar.querySelector('.button');
```

`document.getElementByxx` 通过单一节点获取元素

`document.querySelector` 可以使用任何有效的**CSS选择器**或取元素

- 通过 ID: `#myId`
- 通过类: `.myClass`
- 通过标签: `div`
- 通过属性: `[type="text"]`
- 复杂的组合:

更推荐使用`document.querySelector` 

P.S. 在**只通过ID查找**这一个特定场景下，`getElementById()` 在性能上**略微优于**`querySelector(‘#id’)`因为它的逻辑非常简单直接。

### 写入DOM元素

```jsx
// Create a new div element
let element = document.createElement("div");

// Create a new text node
let textNode = document.createTextNode("Some text");

// Adding and removing elements
element.appendChild(textNode);
element.removeChild(textNode);

// Making changes to attributes
button.setAttribute("disabled", "");
```

### 改变DOM元素的样式

```jsx
// Changing element.style
element.style.left = "50px"; // Note: don't forget units!

// Adding 5px to the left value
let newLeft = parseInt(element.style.left, 10) + 5 + "px";
element.style.left = newLeft;

element.style.backgroundColor = "red"; // Note: camelCase
```

注意只能修改内联样式表中的属性，外部样式表不行。（也许在tailwind CSS中有用）

### 获取DOM元素的计算样式

```jsx
// Getting computed style
let computedStyle = window.getComputedStyle(element, null);
let bgColor = computedStyle.getPropertyValue("background-color");
```

`window.getComputedStyle()` 返回一个元素**最终计算后的所有CSS属性值**，无论这个样式是通过什么方式设置的。

也就是说他得到的是实际的样式值

### 改变元素的CSS选择器

```jsx
// Changing element.classList
element.classList.add("class");
element.classList.remove("class");

// 切换：如果有就删除，没有就添加
element.classList.toggle("class");

// 是否包含
element.classList.contains("class"); // returns boolean if class exists on element
```

### 滚动状态的设定

```jsx
// Get the current scroll position of the page
console.log(window.scrollX);  // 水平滚动位置
console.log(window.scrollY);  // 垂直滚动位置

// Scroll to a position on the page:
window.scrollTo({
    top: 100,           // 垂直滚动到100px
    left: 0,            // 水平滚动到0px
    behavior: "smooth"  // 平滑滚动效果
});
```

# 事件

事件是发生在你正在编程的系统中的事情——当事件发生时，系统产生（或“触发”）某种信号，并提供一种机制，当事件发生时，可以自动采取某种行动（即运行一些代码）。

### 事件处理器

在谈论事件处理器之前先提一下内联的事件处理器（**不推荐使用）**：

```html
<input
	value="Click me"
	onclick="alert('Clicked!')"
	type="button"
>
```

现在来看事件处理器（不推荐使用）：

```jsx
let element = document.getElementById('btn');

element.onclick = () => {
	alert('Button was clicked!');
};
```

他有很多限制和不足，比如说不支持多个处理函数，重复的处理器会覆盖上一个，只能在冒泡阶段等。不过优势是兼容所有浏览器

仅推荐在简单原型开发、学习演示和极其简单的页面交互时使用

### 事件监听器

**EventTarget.addEventListener()**

语法：

```html
addEventListener(type, listener);
addEventListener(type, listener, options);
addEventListener(type, listener, useCapture);
```

- [`type`](https://developer.mozilla.org/zh-CN/docs/Web/API/EventTarget/addEventListener#type)
    - 表示监听[事件类型](https://developer.mozilla.org/zh-CN/docs/Web/API/Document_Object_Model/Events)的大小写敏感的字符串。
- [`listener`](https://developer.mozilla.org/zh-CN/docs/Web/API/EventTarget/addEventListener#listener)
    - 事件监听器可以被指定为回调函数或一个对象。当所监听的事件类型触发时，会接收到一个事件通知（实现了 [`Event`](https://developer.mozilla.org/zh-CN/docs/Web/API/Event) 接口的对象）对象。`listener` 必须是一个实现了 [`EventListener`](https://developer.mozilla.org/zh-CN/docs/Web/API/EventTarget/addEventListener) 接口的对象，或者是一个[函数](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Guide/Functions)。
- [`options` 可选](https://developer.mozilla.org/zh-CN/docs/Web/API/EventTarget/addEventListener#options)
    - [`capture`](https://developer.mozilla.org/zh-CN/docs/Web/API/EventTarget/addEventListener#capture) ：一个布尔值，表示 `listener` 会在该类型的事件捕获阶段传播到该 `EventTarget` 时触发。
- [`useCapture` 可选](https://developer.mozilla.org/zh-CN/docs/Web/API/EventTarget/addEventListener#usecapture)

[**在单个事件上添加多个监听器**](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/Scripting/Events#%E5%9C%A8%E5%8D%95%E4%B8%AA%E4%BA%8B%E4%BB%B6%E4%B8%8A%E6%B7%BB%E5%8A%A0%E5%A4%9A%E4%B8%AA%E7%9B%91%E5%90%AC%E5%99%A8)

通过对 [`addEventListener()`](https://developer.mozilla.org/zh-CN/docs/Web/API/EventTarget/addEventListener) 的多次调用，每次提供不同的处理器，你可以为一个事件设置多个处理器：

```jsx
myElement.addEventListener("click", functionA);
myElement.addEventListener("click", functionB);
```

当点击按钮时，所有处理器函数都会运行。

[**移除监听器**](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/Scripting/Events#%E7%A7%BB%E9%99%A4%E7%9B%91%E5%90%AC%E5%99%A8)

你可以使用 [`removeEventListener()`](https://developer.mozilla.org/zh-CN/docs/Web/API/EventTarget/removeEventListener) 方法删除事件处理器

```jsx
btn.removeEventListener("click", changeBackground);
```

事件处理器也可以通过传递 [`AbortSignal`](https://developer.mozilla.org/zh-CN/docs/Web/API/AbortSignal) 到 [`addEventListener()`](https://developer.mozilla.org/zh-CN/docs/Web/API/EventTarget/addEventListener)，然后在拥有 `AbortSignal` 的控制器上调用[`abort()`](https://developer.mozilla.org/zh-CN/docs/Web/API/AbortController/abort)，从而删除事件处理器。例如，要添加一个可以使用 `AbortSignal` 来删除的事件处理器，可以这样做：

```jsx
const controller = new AbortController();

btn.addEventListener("click",
  () => {
    const rndCol = `rgb(${random(255)}, ${random(255)}, ${random(255)})`;
    document.body.style.backgroundColor = rndCol;
  },
  { signal: controller.signal } // 向该处理器传递 AbortSignal
);

```

然后可以像这样删除上面代码创建的事件处理器：

```jsx
controller.abort(); // 移除任何/所有与该控制器相关的事件处理器
```

对于简单的小程序，清理旧的、未使用的事件处理器是没有必要的，但对于更大的、更复杂的程序，它可以提高效率。另外，删除事件处理器的能力允许你让同一个按钮在不同的情况下执行不同的动作：你所要做的就是添加或删除处理程序。

### 事件对象

事件处理函数内部，你可能会看到一个固定指定名称的参数，例如 `event`、`evt` 或 `e`。这被称为**事件对象**，它被自动传递给事件处理函数，以提供额外的功能和信息。

```jsx
const btn = document.querySelector("button");

function random(number) {
  return Math.floor(Math.random() * (number + 1));
}

function bgChange(e) {
  const rndCol = `rgb(${random(255)}, ${random(255)}, ${random(255)})`;
  e.target.style.backgroundColor = rndCol;
  console.log(e);
}

btn.addEventListener("click", bgChange);
```

在函数中包括一个事件对象 `e`，并在函数中设置背景颜色样式在 `e.target` 上——它指的是按钮本身。事件对象 `e` 的 `target` 属性始终是事件刚刚发生的元素的引用。所以在这个例子中，我们在按钮上设置一个随机的背景颜色，而不是页面。

[**事件对象的额外属性**](https://developer.mozilla.org/zh-CN/docs/Learn_web_development/Core/Scripting/Events#%E4%BA%8B%E4%BB%B6%E5%AF%B9%E8%B1%A1%E7%9A%84%E9%A2%9D%E5%A4%96%E5%B1%9E%E6%80%A7)

大多数事件对象都有一套标准的属性和方法，参阅 [`Event`](https://developer.mozilla.org/zh-CN/docs/Web/API/Event) 获得完整的列表

一些事件对象添加了与该特定类型的事件相关的额外属性。例如，[`keydown`](https://developer.mozilla.org/zh-CN/docs/Web/API/Element/keydown_event) 事件在用户按下一个键时发生。它的事件对象是 [`KeyboardEvent`](https://developer.mozilla.org/zh-CN/docs/Web/API/KeyboardEvent)，它是一个专门的 `Event` 对象，有一个 `key` 属性，告诉你哪个键被按下：

```jsx
const textBox = document.querySelector("#textBox");
const output = document.querySelector("#output");
textBox.addEventListener("keydown", (event) => {
  output.textContent = `You pressed "${event.key}".`;
});
```

### 阻止默认行为

在事件对象上调用 [`preventDefault()`](https://developer.mozilla.org/zh-CN/docs/Web/API/Event/preventDefault) 函数

比如阻止button的默认提交功能

```jsx
const form = document.querySelector("form");
const fname = document.getElementById("fname");
const lname = document.getElementById("lname");
const para = document.querySelector("p");

form.addEventListener("submit", (e) => {
  if (fname.value === "" || lname.value === "") {
    e.preventDefault();
    para.textContent = "You need to fill in both names!";
  }
});
```

### 事件冒泡

事件从被点击的最里面的元素**冒泡**而出，依次触发每个层级上的监听

```html
<body>
  <div id="container">
    <button>点我！</button>
  </div>
  <pre id="output"></pre>
</body>
```

```jsx
const output = document.querySelector("#output");
function handleClick(e) {
  output.textContent += `你在 ${e.currentTarget.tagName} 元素上进行了点击\n`;
}

const container = document.querySelector("#container");
const button = document.querySelector("button");

document.body.addEventListener("click", handleClick);
container.addEventListener("click", handleClick);
button.addEventListener("click", handleClick);
```

结果：

```jsx
你在 BUTTON 元素上进行了点击
你在 DIV 元素上进行了点击
你在 BODY 元素上进行了点击
```

**阻止事件冒泡**

[`Event`](https://developer.mozilla.org/zh-CN/docs/Web/API/Event) 对象有一个可用的函数，叫做 [`stopPropagation()`](https://developer.mozilla.org/zh-CN/docs/Web/API/Event/stopPropagation)，当在一个事件处理器中调用时，可以防止事件向任何其他元素传递。

```jsx
const btn = document.querySelector("button");
const box = document.querySelector("div");
const video = document.querySelector("video");

btn.addEventListener("click", () => box.classList.remove("hidden"));

video.addEventListener("click", (event) => {
  event.stopPropagation();
  video.play();
});

box.addEventListener("click", () => box.classList.add("hidden"));
```

### 事件捕获

是事件冒泡的相反顺序，事件的触发先在*最小嵌套*元素上发生，然后在连续更多的嵌套元素上发生，直到达到目标。具体来说就是容器或嵌套内有事件发生时，最具有监听器的最外层元素的监听器先被触发。

事件捕获默认是禁用的，你需要在 `addEventListener()` 的 `capture` 选项中启用它。

```html
<body>
  <div id="container">
    <button>点我！</button>
  </div>
  <pre id="output"></pre>
</body>
```

```jsx
const output = document.querySelector("#output");
function handleClick(e) {
  output.textContent += `你在 ${e.currentTarget.tagName} 元素上进行了点击\n`;
}

const container = document.querySelector("#container");
const button = document.querySelector("button");

document.body.addEventListener("click", handleClick, { capture: true });
container.addEventListener("click", handleClick, { capture: true });
button.addEventListener("click", handleClick);
```

```jsx
你在 BODY 元素上进行了点击
你在 DIV 元素上进行了点击
你在 BUTTON 元素上进行了点击
```

为什么要同时使用捕获和冒泡功能？在过去的坏日子里，当浏览器的交叉兼容性远不如现在时，Netscape 只使用事件捕捉，而 Internet Explorer 只使用事件冒泡。当 W3C 决定尝试将行为标准化并达成共识时，他们最终确定了这个包括这两种行为的系统，这也是现代浏览器所实现的。

默认情况下，几乎所有的事件处理程序都是在冒泡阶段注册的，这在大多数情况下更有意义。

### 事件委托

是事件冒泡的的一种实用高效的事件处理模式。

核心思想是：**不在每个子元素上单独绑定事件监听器，而是在它们的共同父元素上绑定一个监听器，通过判断事件的目标元素来处理不同子元素的事件**。

例子：页面被分为 16 个区域，我们想在用户点击每个区域时将其设置为随机颜色

```html
<div id="container">
  <div class="tile"></div>
  <div class="tile"></div>
  <div class="tile"></div>
  <div class="tile"></div>
  <div class="tile"></div>
  <div class="tile"></div>
  <div class="tile"></div>
  <div class="tile"></div>
  <div class="tile"></div>
  <div class="tile"></div>
  <div class="tile"></div>
  <div class="tile"></div>
  <div class="tile"></div>
  <div class="tile"></div>
  <div class="tile"></div>
  <div class="tile"></div>
</div>
```

```css
.tile {
  height: 100px;
  width: 25%;
  float: left;
}
```

```jsx
function random(number) {
  return Math.floor(Math.random() * number);
}

function bgChange() {
  const rndCol = `rgb(${random(255)}, ${random(255)}, ${random(255)})`;
  return rndCol;
}

const container = document.querySelector("#container");

container.addEventListener("click", (event) => {
  event.target.style.backgroundColor = bgChange();
});
```

在这个例子中，我们使用 `event.target` 来获取事件的目标元素（也就是内层嵌套的发生事件的元素即.title）

可以使用 `event.currentTarget`来访问处理这个事件的元素（在这个例子中是容器即#container）

# 计时API

### setTimeout

```javascript
setTimeout(callback, delay, arg1, arg2, ...)
```

- callback: 延迟后要执行的回调函数。
- delay: 延迟时间，单位是毫秒（ms）。注意，这是最小延迟时间，实际执行时间可能会稍晚。
- 返回值：一个定时器 ID，用于后续清除

它是一个web API或者说宿主API（在node.js中也有提供，用法相似底层实现不同），用于**在指定的毫秒数后执行一次提供的函数或代码片段**。

调用 `setTimeout` 时，它不会阻塞后续代码的执行。JavaScript 引擎会将回调函数 `print` 和延迟时间注册到浏览器的计时器系统中，然后立即继续执行 `setTimeout` 之后的代码。当指定的时间过去后，浏览器会将 `print` 函数添加到宏任务队列中，等待 JavaScript 引擎的主线程空闲时再去执行它。

当需要避免setInterval可能的回调堆积问题，保证上一次执行完成后再开始下一次任务时，可以使用递归setTimeout完成：

```javascript
function loop() {
  setTimeout(() => {
    console.log('执行一次');
    loop();
  }, 1000);
}

loop();
```



### setInterval

```javascript
const timerId = setInterval(callback, delay, ...args);
```

- callback：要重复执行的函数
- delay：间隔时间（毫秒）
- 返回值：一个定时器 ID，用于后续清除

同样作为API在浏览器和Node.js中提供。用于**按照固定时间间隔重复执行一段代码**。

setInterval同样异步执行，它会注册定时任务，等待到达 delay 时间后，将回调放入宏任务队列。等待主线程空闲时执行。

不过要注意，setInterval不管上一次回调是否执行完成，都会固定时间间隔注册回调，当主线程繁忙导致回调延迟执行，或回调执行时间超过了间隔时，多个回调可能堆积。
