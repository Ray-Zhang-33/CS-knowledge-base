## HTTP缓存技术

### 强制缓存

- 在缓存未过期时不发请求，直接用本地缓存
- 强缓存失效后发请求，但可能返回 304（不传 body）

利用两个 HTTP 响应头部：

- `Cache-Control`， 是一个相对时间，优先级更高

  ```json
  Cache-Control: public, max-age=31536000, immutable
  ```

  - public：响应可以被任何中间代理和客户端缓存
  - private：响应只能被最终用户客户端（浏览器）缓存
  - no-cache：可以缓存但每次使用前必须向源服务器验证
  - no-store：完全不缓存任何内容
  - max-age：从请求时间开始缓存可重用的最长时间（秒）

- `Expires`，是一个绝对时间

  ```json
  Expires: Wed, 21 Oct 2026 07:28:00 GMT
  Expires: 0 // 强制过期
  Expires: -1 //已过期
  ```

### 协商缓存

配合强制缓存使用，当未能命中强制缓存的时候，才发起协商缓存字段请求

- 两种机制
  - 使用`If-Modified-Since`和`Last-Modified`实现
  - 使用`If-None-Match`和`ETag`实现，`Etag`优先级高于`Last-Modified`



# Cookie

由于HTTP协议是没有状态的，Cookie被使用于维持一定的状态。	

Cookie 本身是一个标识符（ID），这个 ID 本身不包含用户的敏感数据，主要用于记录会话状态、身份验证和跟踪用户行为。它由服务端产生，发送给浏览器后保存到本地，后续的http请求中会被包含在头部中发回服务器。

**工作流程：**

- 设定Cookie

  - 通过HTTP 响应消息中的 `Set-Cookie` 头行，服务器向用户“颁发”Cookie

    ```http
    HTTP/1.1 200 OK
    Set-Cookie: sessionid=38afes7a8; Path=/; HttpOnly
    ```

    这行代码告诉浏览器：“请创建一个 Cookie，名称为 `sessionid`，值是 `38afes7a8`，以后访问本站点 (`Path=/`) 时要记得发回给我。”

- 使用Cookie

  - 在收到并保存了 Cookie 之后，浏览器此后向**同一域名**发起的每一个 HTTP 请求中，都会***自动携带**这个头部。

    ```http
    GET /cart HTTP/1.1
    Host: www.example.com
    Cookie: sessionid=38afes7a8
    ```

    这行代码告诉服务器：“我是之前那个 `sessionid` 为 `38afes7a8` 的用户。” 服务器看到这个，就能“认出”你。


-  Cookie 文件储存于用户的电脑上（由浏览器管理），它本质上是一个小型数据库，按照域名来存储键值对（Cookie 名称和值），以及相关的属性（如过期时间、安全设置等）。
-  服务器通过请求中的 `Cookie` 头拿到 ID（如 `sessionid=38afes7a8`）后，它会用这个 ID 作为“钥匙”，去自己的**后端数据库**里查找匹配的记录。这条记录里才存放着与该会话相关的所有信息，如你的用户ID、登录状态、购物车商品列表、偏好设置等。
-  Cookie可以手动设置过期时间。最常见的是主动过期，有绝对时间、相对时间和会话结束后过期，也可以通过服务器的指令删除，以及用户手动清除。

**Cookie的缺点**

- 在http中明文传输，不够安全易篡改
- 每次请求携带cookie造成增加网络流浪，浪费性能
- 储存容量小，一般为4kb



# localStorage

浏览器本地存储，允许在浏览器中长期储存键值数据，容量较大一般为5MB。

- 储存的数据在客户端浏览器永久保存

- 每个网站只能访问自己域下的localStorage，不能跨域访问；也不支持在多个浏览器之间共享
- 可用于储存用户个人偏好设置

```javascript
// 根据键名添加数据项
localStorage.setItem(key, value);

// 根据键名从localStorage获取数据
const value = localStorage.getItem(key);

// 根据键名从localStorage移除数据项
localStorage.removeItem(key);

// 清空localStorage中的所有数据
localStorage.clear();
```


# sessionStorage

sessionStorage是会话储存，空间一般为5MB。

- 仅在浏览器页面和窗口打开期间存续，关闭页面或窗口会清除对应的sessionStorage
- 每个标签/窗口间数据独立，即使多个页面URL相同也会具有独立的sessionStorage
- 可用于多步骤表单的数据临时存储