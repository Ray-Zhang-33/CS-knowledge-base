# Axios

Axios 是一个基于Promise交互模式的网络请求库。在浏览器环境，其底层通信机制为 XMLHttpRequest (XHR)，Node环境下自动切换到原生`http`模块。

## 示例

Axios 天然返回 Promise，async / await 没有改变 Axios 的行为，只是语法糖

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



## 与Fetch比较

虽然有了更现代的 `fetch` API。但 Axios 诞生时及后续发展中，依然选择封装 XHR，这使得它拥有一些 `fetch` 暂时难以优雅实现（甚至无法实现）的工程化功能：

- 进度监控：上传/下载进度
- 自动转换 JSON 数据：默认会自动将服务器返回的 JSON 字符串转换为 JavaScript 对象，也会自动序列化发送的对象
- 请求取消 ：处理搜索框联想（防抖）或切换页面需要关停旧请求时，取消功能至关重要



**为什么 Fetch 还没完全取代 Axios？**

虽然 `fetch` 是 Web 标准，但它设计得非常底层。它只负责发送请求，而把许多实际开发中需要的工程化需求如超时处理、公共配置、统一报错处理等留给了开发者自己。`Axios` 就像是一个精装修的房子拎包即可入住；而 `fetch` 就像是一个清水房，虽然地段好（原生支持），但你需要自己刷墙、铺地板（封装各种逻辑）。



## API

Axios 实际上只有一种请求方式，就是`axios(config)`。

内部最终都会归一到同一个配置对象:

```javascript
// 真正Axios API，其余的都是语法糖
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



## 请求取消

Axios 支持通过 `AbortController` 取消请求。常见场景是 React 组件卸载时取消请求，避免组件已经销毁，但请求返回后仍然执行 `setState`。比如用户快速切换页面时，旧请求覆盖新请求的数据。

```javascript
const controller = new AbortController();

axios.get("/users", {
  signal: controller.signal
})
.then(response => {
  console.log(response.data);
})
.catch(error => {
  if (axios.isCancel(error)) {
    console.log("请求取消");
  } else {
    console.error(error);
  }
});


async function getUsers() {
  try {
    const response = await axios.get("/users", {
      signal: controller.signal
    });
    console.log(response.data);
  } catch (error) {
    if (axios.isCancel(error)) {
      console.log("请求取消");
    } else {
      console.error(error);
    }
  }

// 需要时取消请求
controller.abort();
```

在React组件中的示例：

```jsx
import { useEffect, useState } from "react";
import axios from "axios";

function UserList() {
  const [users, setUsers] = useState([]);

  useEffect(() => {
    // 创建 AbortController
    const controller = new AbortController();

    async function fetchUsers() {
      try {
        const response = await axios.get(
          "https://api.example.com/users",
          {
            signal: controller.signal
          }
        );
        setUsers(response.data);
      } catch (error) {
        // 判断是否是主动取消请求
        if (axios.isCancel(error)) {
          console.log("请求已取消");
        } else {
          console.error("请求失败:", error);
        }
      }
    }
    fetchUsers();

    // 组件卸载时取消请求
    return () => {
      controller.abort();
    };
  }, []);

  return (
    <div>
      {users.map(user => (
        <div key={user.id}>
          {user.name}
        </div>
      ))}
    </div>
  );
}

export default UserList;
```



Last updated: 29/07/2026
