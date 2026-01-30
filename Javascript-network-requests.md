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



# Axios

Axios 是一个交互模式基于Promise的网络请求库，其底层通信机制使用 **XMLHttpRequest (XHR)**

浏览器环境使用XHR，Node环境下自动切换到原生`http`模块



## 与Fetch比较

虽然有了更现代的 `fetch` API。但 Axios 诞生时及后续发展中，依然选择封装 XHR，这使得它拥有一些 `fetch` 暂时难以优雅实现（甚至无法实现）的工程化功能：

- **进度监控 (Progress Monitoring)**：上传/下载进度
- **请求拦截与响应拦截 (Interceptors)**：通过 CancelToken）
- **自动转换 JSON 数据**：默认会自动将服务器返回的 JSON 字符串转换为 JavaScript 对象，也会自动序列化发送的对象
- **请求取消 (Request Cancellation)**：处理搜索框联想（防抖）或切换页面需要关停旧请求时，取消功能至关重要



**为什么 Fetch 还没完全取代 Axios？**

虽然 `fetch` 是 Web 标准，但它设计得非常底层。它只负责发送请求，而把许多实际开发中需要的**工程化需求**（如超时处理、公共配置、统一报错处理）留给了开发者自己。

Axios 就像是一个**精装修的房子**，拎包入住；而 `fetch` 就像是一个**清水房**，虽然地段好（原生支持），但你需要自己刷墙、铺地板（封装各种逻辑）。



## API

Axios 实际上只有一种请求方式，就是`axios(config)`。

内部最终都会归一到同一个配置对象:

```javascript
// 真正的 Axios API 只有这个，其余的都是语法糖
axios({
  method,
  url,
  params,
  data,
  headers,
  ...
})
  
// 例如，发起一个post请求
axios({
  method: 'post',
  url: '/user/12345',
  data: {
    firstName: 'Fred',
    lastName: 'Flintstone'
  }
});

// 其与request方式等价
axios.request({
  method: 'put',
  url,
  data,
  headers,
});
```



**Axios签名方法集合**

也叫请求方式别名

```javascript
// Axios 的底层通用入口，所有别名方法 最终都会走这里
axios.request(config)

// http method
axios.get(url[, config])
axios.head(url[, config])
axios.post(url[, data[, config]])
axios.put(url[, data[, config]])
axios.delete(url[, config])
axios.patch(url[, data[, config]])
axios.options(url[, config])

// axios高级封装方法，method仍然是POST / PUT / PATCH
	// 自动把 data 转成 FormData
	// 自动设置 Content-Type: multipart/form-data
axios.postForm(url[, data[, config]])
axios.putForm(url[, data[, config]])
axios.patchForm(url[, data[, config]])

// 注：[ ]内包裹的内容，是可选参数
```



## 示例

- Axios **天然返回 Promise**
- async / await **没有改变 Axios 的行为**，只是语法

```javascript
// PUT示例，使用了async/await语法糖的同步写法
// frontend/services/acceptBooking.js
import axios from 'axios';
import backendConfig from '../../backend.config.json';

const BACKEND_PORT = backendConfig.BACKEND_PORT || 5005;

const acceptBooking = async (bookingId) => {
  const token = localStorage.getItem('token');
  const response = await axios.put(`http://localhost:${BACKEND_PORT}/bookings/accept/${bookingId}`, // url参数
    {},  // data参数
    {    // config参数
      headers: {
        'Authorization': `Bearer ${token}`,
        'Content-Type': 'application/json',
      },
    }
  );
  return response.status;
};

export default acceptBooking;
```

```javascript
// 以上相同的PUT示例，纯Promise 写法
const acceptBooking = (bookingId) => {
  const token = localStorage.getItem('token');

  return axios.put(
    `http://localhost:${BACKEND_PORT}/bookings/accept/${bookingId}`,
    {},
    {
      headers: {
        Authorization: `Bearer ${token}`,
        'Content-Type': 'application/json',
      },
    }
  )
  .then((response) => response.status)
  .catch((error) => {
    throw error;
  });
};
```

