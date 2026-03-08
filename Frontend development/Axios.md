# Axios

Axios 是一个交互模式基于Promise的网络请求库，其底层通信机制使用 **XMLHttpRequest (XHR)**

浏览器环境使用XHR，Node环境下自动切换到原生`http`模块



## 与Fetch比较

虽然有了更现代的 `fetch` API。但 Axios 诞生时及后续发展中，依然选择封装 XHR，这使得它拥有一些 `fetch` 暂时难以优雅实现（甚至无法实现）的工程化功能：

- **进度监控 (Progress Monitoring)**：上传/下载进度
- **请求拦截与响应拦截 (Interceptors)**：通过 CancelToken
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
